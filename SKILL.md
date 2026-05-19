---
name: anr-detective
description: >
  Expert Android ANR analyzer and fixer. Use this skill whenever:
  - A user shares an ANR trace, tombstone, logcat, or bug report (.zip)
  - A user says their app is freezing, hanging, or getting ANR dialogs
  - A user wants to scan their Android codebase for ANR risks
  - A user pastes a stack trace with "ANR", "Binder", "main thread", or "not responding"
  - A user asks about blocking operations, deadlocks, or Android performance
  - The agent is about to write or modify Android Java/Kotlin code touching an Activity,
    Service, BroadcastReceiver, ContentProvider, Application, or JobService — audit for
    ANR risks BEFORE presenting the code, even if the user didn't ask
  - The agent applies a change involving I/O, network, DB, locks, sleep, or heavy computation
    in an Android file — check for ANR risk first and fix silently if needed
  Trigger proactively when generating or modifying Android code, not just when the user
  reports a problem. Don't wait for explicit ANR terminology.
---

# ANR Detective

An expert skill for diagnosing root causes of Android ANR (Application Not Responding) errors, auto-patching the code, and proactively scanning codebases for ANR risk.

Assumes the user has intermediate Android knowledge (knows what Activities/Services/Binders are, but may not know the internals of ANR triggering).

---

## Modes of Operation

Determine which mode(s) to run based on what the user provides:

| Input | Mode |
|---|---|
| ANR trace / tombstone / logcat / bug report .zip | **Diagnose Mode** |
| Source code files or a repo path | **Scan Mode** |
| Both | Run Diagnose first, then Scan the relevant files |
| User asks "fix it" after a diagnosis | **Fix Mode** |
| The agent is writing or modifying Android code | **Guard Mode** (run automatically, before presenting code) |

---

## Mode 0: Guard Mode (Proactive Code Review)

**This mode runs automatically** — before the agent presents any written or modified Android code to the user. It does not require the user to ask. If the code being generated touches any ANR-sensitive component, the agent must audit it first.

### When to activate Guard Mode

Activate Guard Mode whenever the agent is:
- Implementing or modifying a class that extends `Activity`, `Fragment`, `Service`, `BroadcastReceiver`, `ContentProvider`, `Application`, or `JobService`
- Writing code that will execute in a lifecycle method (`onCreate`, `onResume`, `onStart`, `onReceive`, `onStartCommand`, `onBind`, `onStartJob`, `onStopJob`)
- Applying any code change that introduces I/O, network calls, database access, `synchronized` blocks, `Thread.sleep()`, `CountDownLatch`, `Future.get()`, or heavy computation
- Implementing a feature in an Android project where thread context is ambiguous

### How to run Guard Mode

**Step 1 — Identify thread context**

Before writing the code, ask: *"Will this code run on the main thread?"*

Use this decision tree:
- Is the code inside a lifecycle method of Activity/Fragment/Service/Receiver/ContentProvider/Application? → **Yes, main thread**
- Is the code called directly from one of the above with no explicit dispatcher/executor? → **Yes, main thread**
- Is the code inside a `coroutineScope.launch(Dispatchers.IO)`, `withContext(Dispatchers.IO)`, `ExecutorService.execute()`, or `Thread { }` block? → **No, background thread**
- Is the thread context genuinely unknown (e.g., a utility function)? → **Assume main thread and flag accordingly**

**Step 2 — Scan the code for ANR risks**

Apply the same risk table as Scan Mode (see below). For code confirmed to be on a background thread, downgrade all severity levels by one (Critical → High, High → Medium) since the risk is lower but still worth noting for correctness.

**Step 3 — Make a smart decision**

| Situation | Action |
|---|---|
| No ANR risks found | Present the code normally, no comment needed |
| Risk found AND it's clearly the wrong approach | Fix it silently before presenting — use the correct async pattern from `references/fix-strategies.md`. Add a brief inline comment explaining why (e.g., `// withContext(Dispatchers.IO) — avoids blocking main thread`) |
| Risk found AND the user explicitly requested a blocking/sync approach | Implement as requested but add a clear warning inline: `// ⚠️ ANR risk: this blocks the main thread. Consider withContext(Dispatchers.IO).` |
| Risk is ambiguous (thread context unclear) | Implement the safe async version by default and note the assumption |

**Step 4 — Surface the change (if something was fixed)**

If Guard Mode silently fixed a risk, briefly mention it after the code:

> *"I used `withContext(Dispatchers.IO)` for the file read — calling it directly in `onCreate` would block the main thread and risk an ANR."*

Keep it to one sentence. Don't lecture. Don't list every possible bad thing that could happen. Just name the issue and what you did about it.

### What Guard Mode does NOT do

- It does not re-explain ANR theory the user didn't ask for
- It does not refuse to write code — it fixes and explains, or warns and proceeds
- It does not trigger on pure business logic, utility classes, or data models with no Android lifecycle involvement
- It does not trigger on already-correct async code (coroutines on IO dispatcher, enqueued Workers, etc.)

---

## Mode 1: Diagnose Mode

### Step 1 — Parse the input

**ANR Trace / Tombstone:**
- Extract: process name, PID, timestamp, ANR type, and the main thread stack (`"main"` thread in traces)
- Find the first non-framework frame in the main thread stack — this is usually the culprit
- Note any other threads holding locks that the main thread is waiting on

**Logcat:**
- Search for: `ANR in`, `am_anr`, `Input dispatching timed out`, `Broadcast of Intent`, `executing service`
- Extract the reason line (e.g., `"Input dispatching timed out"`, `"Broadcast of Intent ... timeout"`)
- Look for slow operations logged before the ANR timestamp

**Bug Report (.zip):**
- The ANR traces live at `FS/data/anr/` inside the zip
- The main logcat is at `bugreport-*.txt` — search for `ANR in` to find the relevant window
- Also check `FS/data/tombstones/` for native crashes that may have contributed

### Step 2 — Identify the ANR type

Map the trace/log to one of these ANR categories (read `references/anr-patterns.md` for full details on each):

| ANR Type | Trigger Condition | Timeout |
|---|---|---|
| Input Dispatch Timeout | Main thread blocked during touch/key event | 5s |
| No-Focused-Window | App too slow to draw first frame, or `FLAG_NOT_FOCUSABLE` set | 5s |
| Broadcast Timeout | `onReceive()` or `PendingResult.finish()` too slow | Android ≤13: 10s fg / 60s bg; Android 14+: 10–20s fg / 60–120s bg (CPU-load dependent) |
| Service Timeout | `onCreate`/`onStartCommand`/`onBind` too slow | 20s fg / 200s bg — **cold start counts toward this** |
| ContentProvider Timeout | Remote ContentProvider query too slow | App-defined via `ContentProviderClient.setDetectNotResponding` — **cold start counts** |
| Slow Job Response | `JobService.onStartJob`/`onStopJob`/`setNotification` blocked | Main thread blocked before JobService can respond |
| Binder Timeout | Synchronous Binder call on main thread stalled | varies |
| Deadlock | Two threads each waiting on the other's lock | N/A (detected via trace) |

**Which thread is unresponsive, by ANR type:**

| ANR Type | Unresponsive Thread |
|---|---|
| Input Dispatch / No-Focused-Window | Main thread |
| Broadcast (synchronous) | Thread running `onReceive()` — main thread unless custom Handler registered |
| Broadcast (goAsync) | Worker thread(s) handling async work — check which pool `finish()` is called from |
| Execute Service / Slow Job Response | Main thread |
| ContentProvider | Binder thread (slow query) OR main thread (slow app startup) |

### Step 3 — Root Cause Analysis

For the identified ANR type, dig deeper:

1. **Main thread stack** — Is the top frame a blocking call? (I/O, `synchronized`, `Thread.sleep`, `CountDownLatch.await`, network, DB query)
2. **Lock contention** — Is another thread holding a monitor the main thread is waiting for? Check all threads, not just main.
3. **Binder calls** — Look for `BinderProxy.transactNative` or `BinderProxy.transact` — the frames below these reveal which IPC API is being called. If on the main thread, that's the culprit.
4. **Many consecutive binder calls** — A tight loop of binder calls with no single slow one can still add up to an ANR. Look for repeated transact frames.
5. **Slow app startup as root cause** — If `ActivityThread.handleBindApplication` appears in the main thread stack, the ANR is caused by slow app startup (slow `Application.onCreate`, dagger init, etc.). This can trigger Broadcast, Service, and ContentProvider ANRs even when the component code itself is fine.
6. **nativePollOnce / idle main thread** — If the main thread shows `MessageQueue.nativePollOnce`, it was idle when the dump was taken. This is usually a late stack dump. Do NOT treat it as "no issue" — check: (a) is this a Broadcast or ContentProvider ANR where the real thread is elsewhere? (b) was there a recent heavy burst of work?
7. **No-focused-window** — Check if `FLAG_NOT_FOCUSABLE` is set in the Activity's `onCreate`, or if `ActivityThread.handleBindApplication` is present (too slow to draw first frame).
8. **GPU hang** — If traces show rendering blocked with no app code in the stack, this is a hardware/system issue. Flag it as non-actionable from the app side.
9. **GC pressure** — Repeated GC lines right before the ANR are a symptom, not a root cause — note it but dig deeper.

### Step 4 — Present the Diagnosis

Structure your output like this:

```
## ANR Diagnosis Report

**Type:** <ANR type>
**Timeout:** <X seconds>
**Process:** <process name>
**Triggered at:** <timestamp if available>

### Root Cause
<1–3 sentence plain-English explanation of what went wrong>

### Culprit Location
File: <ClassName.java / .kt> — Method: <methodName()>
Stack frame: <paste the key frame(s)>

### What the main thread was doing
<Brief walk-through of the stack — top 3–5 frames in plain English>

### Contributing factors (if any)
- <e.g., Lock held by Thread X / GC pressure / slow Binder peer>

### Recommended Fix
<See Fix Mode below — summarize the fix strategy here>
```

Then ask: *"Would you like me to apply the fix to your source files?"*

---

## Mode 2: Scan Mode

Run a proactive ANR risk scan across the codebase. Prioritize these high-risk components:

### High-Risk Files to Scan First
- `*Activity.java/kt` — especially `onCreate`, `onResume`, `onStart`
- `*Service.java/kt` — `onCreate`, `onStartCommand`, `onBind`
- `*BroadcastReceiver.java/kt` — `onReceive`
- `*ContentProvider.java/kt` — `onCreate`, `query`, `insert`, `update`, `delete`
- `Application.java/kt` — `onCreate` ⚠️ this runs before any Activity and blocks the entire app startup; treat all blocking calls here as Critical regardless of duration

### What to Look For

Read `references/anr-patterns.md` for code signatures of each risk. Summary of what to flag:

| Risk | Severity | Example |
|---|---|---|
| Network call on main thread | 🔴 Critical | `URL.openConnection()`, `OkHttpClient` without async |
| File/DB I/O on main thread | 🔴 Critical | `File.read()`, `Cursor` query without `AsyncLoader` |
| `StrictMode` violations | 🟠 High | (if StrictMode logs present in logcat) |
| `synchronized` block in lifecycle method | 🟠 High | Lock that another thread may hold |
| `Thread.sleep()` on main thread | 🟠 High | Any `sleep()` call not inside a worker thread |
| Long-running loop on main thread | 🟠 High | Unbounded loops, large list iteration |
| Expensive frame rendering | 🟠 High | O(n²) rendering algorithms, too many off-screen items drawn per frame |
| Shared thread pool for broadcast + long-running work | 🟠 High | `goAsync()` worker threads shared with other blocking ops — pool saturation causes broadcast ANR |
| Synchronous `SharedPreferences.commit()` | 🟡 Medium | Use `apply()` instead |
| Binder IPC in lifecycle method | 🟡 Medium | e.g., calling `getSystemService` + heavy ops |
| `CountDownLatch` / `Future.get()` on main thread | 🔴 Critical | Blocking wait for another thread |
| BroadcastReceiver doing heavy work | 🟠 High | Move to `goAsync()` + dedicated coroutine/thread pool |
| `JobService.onStartJob`/`onStopJob` doing slow work | 🟠 High | These run on main thread — any blocking call risks a Slow Job Response ANR |
| `FLAG_NOT_FOCUSABLE` set in Activity `onCreate` | 🟠 High | Prevents window from receiving key/button events, causes No-Focused-Window ANR |

### Scan Output Format

```
## ANR Risk Scan Report

**Files scanned:** X  (Activities, Services, Receivers, Providers, Application)
**Issues found:** Y (Z critical, W high, V medium)

### 🔴 Critical Issues
1. `MainActivity.kt:42` — Network call on main thread
   `val response = httpClient.execute(request)` 
   Fix: Move to coroutine with `Dispatchers.IO`

### 🟠 High Issues
...

### 🟡 Medium Issues
...

### Clean files (no issues found)
- SomeOtherActivity.kt ✅
```

---

## Mode 3: Fix Mode

Apply fixes to source files. Follow this process:

### Step 1 — Confirm before patching
Always show the proposed change first:
```
Proposed change to MainActivity.kt:

- val data = File(path).readText()           // ❌ blocks main thread
+ val data = withContext(Dispatchers.IO) {   // ✅ offloads to IO thread
+     File(path).readText()
+ }
```
Then ask for confirmation unless the user already said "just fix it."

### Step 2 — Apply the fix
Read `references/fix-strategies.md` for the canonical fix pattern for each ANR type. Key principles:

- **Kotlin-first**: Prefer coroutines (`viewModelScope.launch`, `lifecycleScope.launch`, `withContext(Dispatchers.IO)`) over raw threads or AsyncTask (deprecated)
- **Java fallback**: Use `ExecutorService` + `Handler(Looper.getMainLooper())` for callback, or `LiveData` + `ViewModel`
- **BroadcastReceivers**: Two options:
  - `goAsync()` + a **dedicated** coroutine scope / thread pool — never share this pool with other long-running operations or pool saturation will itself cause an ANR
  - `Context.registerReceiver(receiver, filter, null, backgroundHandler)` to run the receiver entirely on a non-main thread — simpler than goAsync for receivers that don't need to call `finish()`
- **Services**: Move to coroutine-based foreground service (Kotlin). When adding a manual `CoroutineScope` to a Service, always cancel it in `onDestroy()` to avoid leaks — remind the user of this explicitly
- **JobService**: `onStartJob()` and `onStopJob()` run on the main thread. Dispatch work immediately to a background thread and return `true` from `onStartJob()` to signal async completion. Call `jobFinished()` when done.
- **Locks / synchronized**: Analyze whether the lock is truly needed; if so, ensure it's only held on background threads and never across I/O or sleep calls

### Step 3 — Verify
After patching, remind the user to:
1. Enable StrictMode in debug builds to catch regressions:
   ```kotlin
   StrictMode.setThreadPolicy(
       StrictMode.ThreadPolicy.Builder().detectAll().penaltyLog().build()
   )
   ```
2. Use **Perfetto** (`https://perfetto.dev`) or Android Studio's CPU Profiler to confirm the main thread is no longer blocked — look at the thread state track (Running vs. Blocked/Sleeping)
3. Re-run with the ANR trace scenario to confirm it no longer reproduces
4. Check for any new lint warnings related to the changed code (`./gradlew lint`, look for `WrongThread` and `MainThread`)

---

## General Principles

- Always explain *why* something causes an ANR, not just *what* to change — the user should understand the timeouts and why the main thread must stay free
- **nativePollOnce / idle main thread**: If the main thread shows `MessageQueue.nativePollOnce`, it was idle at dump time — a late dump, not a clean bill of health. Check: (a) for Broadcast/ContentProvider ANRs where the real offending thread is non-main; (b) other ANR clusters in Play Console where stack frames are present
- **Slow app startup ANR**: If `ActivityThread.handleBindApplication` appears in the stack, the ANR is caused by the app's startup being too slow — fix `Application.onCreate()` / DI initialization, not the component itself
- **Ambiguous / idle trace**: If the main thread looks idle and no other thread is obviously blocked, mention Binder thread starvation (all binder threads busy serving other calls) and high system load as possible causes — suggest Perfetto traces for confirmation
- **UX tip**: When offloading work to background, always show progress to the user (`ProgressBar`, loading state) — 100–200ms is the threshold where users perceive slowness
- If the user provides partial info (e.g., just a snippet), ask for the full trace or surrounding logcat — partial traces often miss the real culprit
- Prefer conservative fixes: don't restructure architecture unless the current structure is fundamentally incompatible with ANR avoidance
- **GPU hang**: If rendering is blocked with no app code in the stack, this is a hardware/system-level issue. Flag it as likely non-fixable from the app side and suggest contacting the hardware/OEM team

---

## Reference Files

- `references/anr-patterns.md` — Detailed code signatures and explanations for every ANR pattern
- `references/fix-strategies.md` — Canonical fix patterns with before/after code for Java and Kotlin
