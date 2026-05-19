# 🕵️‍♂️ ANR Detective

[![NPM Version](https://img.shields.io/npm/v/anr-detective.svg?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/package/anr-detective)
[![NPM Downloads](https://img.shields.io/npm/dm/anr-detective.svg?style=flat-square)](https://www.npmjs.com/package/anr-detective)
[![Android](https://img.shields.io/badge/Platform-Android-3DDC84.svg?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF.svg?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Java](https://img.shields.io/badge/Language-Java-ED8B00.svg?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**ANR Detective** is a professional diagnostic, static scanning, and auto-patching toolkit designed to eliminate **Application Not Responding (ANR)** errors, thread deadlocks, and slow startup bottlenecks in Android applications.

Whether you're dealing with cryptic production traces from the Google Play Console, laggy main thread frames, or complex lock contentions, ANR Detective acts as your dedicated specialist—pinpointing root causes, scanning codebases for dormant risks, and generating safe, modern Kotlin/Java asynchronous patches.

---

## 🚀 Key Features

*   **⚡ Trace & Logcat Diagnosis:** Parse raw stack traces, tombstone files, system logcats, and bug report `.zip` folders to reveal exactly where the main thread was blocked.
*   **🔍 Proactive Code Scanner:** Static analysis of high-risk components (Activities, Services, BroadcastReceivers, ContentProviders, and Application classes) to catch blocking calls before they hit production.
*   **🛠️ Safe Asynchronous Auto-Patching:** Generates drop-in replacements using Kotlin Coroutines, modern Jetpack standards (Room, DataStore), or classic Java `ExecutorService` patterns.
*   **🛡️ Active Guard Mode:** Automatically reviews thread context and audits newly written or modified Android code for blockages in lifecycle events.

---

## 🗺️ How It Works (ANR Detective Workflow)

The diagnostic and resolution pipeline follows a structured flow from intake to verification:

```mermaid
graph TD
    A[Input: Trace, Logcat, ZIP, or Codebase] --> B{Determine Mode}
    
    B -->|Trace/Logcat provided| C[Diagnose Mode]
    B -->|Codebase provided| D[Scan Mode]
    
    C --> C1[Identify ANR Type & Timeout]
    C --> C2[Perform Root Cause Analysis]
    C --> C3[Locate Thread/Lock Culprit]
    C3 --> E[Diagnosis Report]
    
    D --> D1[Scan Application, Activity, Service, Receiver, Provider]
    D --> D2[Apply Severity Checklist]
    D2 --> F[Static Risk Scan Report]
    
    E --> G[Fix Mode]
    F --> G
    
    G --> G1[Generate Safe Async Patches]
    G1 --> H[Verification: StrictMode, Perfetto, CPU Profiler]
```

---

## 📁 Repository Structure

*   **[`SKILL.md`](SKILL.md)**: The core AI agent skill definition. It configures LLM assistants to act as expert ANR diagnostics and auto-patching agents across four distinct operation modes.
*   **[`references/anr-patterns.md`](references/anr-patterns.md)**: Detailed trace signatures, timeout budgets, common causes, and code snippets for 12 major ANR classes (including Input Dispatch, Broadcast, Service, Binder, Deadlocks, No-Focused-Window, and Slow Job Response).
*   **[`references/fix-strategies.md`](references/fix-strategies.md)**: A canonical directory of "before/after" code changes demonstrating how to move blocking ops off the main thread in both Kotlin (Coroutines, Flow) and Java.

---

## 📖 Operational Modes

ANR Detective operates dynamically depending on the input provided:

### 1. 🔍 Diagnose Mode
Takes raw logs or dumps and breaks down the exact thread states.
*   **Supported Inputs:** Google Play Console ANR traces, logcat entries, tombstone native reports, and raw Android Bug Report `.zip` archives (parsing `FS/data/anr/` and `bugreport-*.txt`).
*   **Output:** A structured, plain-English report detailing the ANR type, timeout limit, exact file/method culprit, callstack breakdown, contributing factors (e.g., lock contention, binder saturation), and recommended fixes.

### 2. 🕵️ Scan Mode
Runs static analysis of source code files, prioritizing high-risk entry points.
*   **Application Class (`Application.onCreate`):** Blocks all app startups. Blocking calls here are labeled **Critical** regardless of duration.
*   **Activities & Fragments:** Scanning crucial lifecycle methods (`onCreate`, `onResume`, `onStart`).
*   **Services & JobServices:** Ensuring initialization and job starts offload computational tasks.
*   **BroadcastReceivers:** Identifying receivers running on the main thread that exceed the 10s foreground budget.

### 3. 🛠️ Fix Mode
Generates safe, compiler-compliant patches matching the exact Kotlin/Java guidelines of your project.
*   **Kotlin-First:** Utilizes structured concurrency (`viewModelScope`, `lifecycleScope`, `withContext(Dispatchers.IO)`).
*   **Java Fallback:** Uses robust `ExecutorService` and `Handler(Looper.getMainLooper())` setups.
*   **Receiver Optimizations:** Correctly hooks up `goAsync()` or applies off-thread custom handlers (`registerReceiver` with a background Handler).

### 4. 🛡️ Guard Mode (Proactive Review)
Runs automatically in agent workflows. Before presenting newly written or modified Android code, it audits the code's thread context. If a blocking I/O, sync block, or heavy computation is detected inside a main-thread-bound method, it automatically rewrites the code using safe async blocks before presentation.

---

## 🚨 ANR Risk Checklist & Severity Levels

Static scans categorize code smells based on their potential to block the main thread and trigger an OS-level ANR dialog:

| Risk Pattern | Severity | Impacted Area | Recommended Alternative |
|:---|:---:|:---|:---|
| **Network call on main thread** | 🔴 Critical | Network / API | Move to Coroutines on `Dispatchers.IO` / Async OkHttp |
| **File / Database I/O on main thread** | 🔴 Critical | Storage / Room | Suspend functions / `lifecycleScope` / loaders |
| **Wait on Latch or Future on main thread** | 🔴 Critical | Threading | Replace `latch.await()` and `Future.get()` with coroutines |
| **Broadcasting / Service heavy logic** | 🟠 High | Broadcast / Service | Use `goAsync()` or offload to background threads |
| **Deadlock Risk / Monitor Contention** | 🟠 High | Concurrency | Standardize lock ordering or use concurrent collections |
| **Thread.sleep() in main lifecycle** | 🟠 High | Lifecycle | Replace with coroutines `delay()` |
| **Synchronous SharedPreferences.commit()** | 🟡 Medium | Storage | Swap with `apply()` or upgrade to Jetpack `DataStore` |
| **Tight Binder / IPC loop in lifecycle** | 🟡 Medium | System API | Cache system service results, offload query to thread |

---

## 💻 Command-Line Interface (CLI)

ANR Detective can be run directly from your terminal to scan directories locally. This makes it perfect for manual audits and automated CI/CD pipelines.

### Quick Start (npx)
You do not need to install the package to run a scan. Simply execute:
```bash
npx anr-detective --path /path/to/android/project
```

### Global Installation
Alternatively, install it globally via npm:
```bash
npm install -g anr-detective
```
And run it inside any project directory:
```bash
anr-detective
```

### Options & Flags
Configure the CLI execution to fit your environment:
*   **`--install, -i, install`**: Runs the interactive setup manager, allowing you to select and install the ANR Detective skill for Claude Code, Copilot, Trae, Cursor, Windsurf, Aider, Warp, or Gemini using a beautiful keyboard-controlled checkbox menu.
*   **`--path <dir>`**: Target folder to scan or configure (defaults to your current working directory).
*   **`--json`**: Outputs results strictly as a JSON object, making it easy to parse in build pipelines or reporting dashboards.
*   **`--fail-on <severity>`**: Specifies the threshold level that causes a non-zero exit code (`1`). Options are `critical`, `high`, and `medium` (default: `critical`).

### 🤖 AI Assistant & Editor Setup
To easily register the ANR Detective AI Skill with your favorite coding tools, run:
```bash
npx anr-detective install
```
*(Alternatively, you can run `npx anr-detective --install` or `npx anr-detective -i`)*

> [!TIP]
> The setup manager uses a premium interactive terminal checkbox layout. Use the **Up/Down Arrow Keys** to navigate, press **`[Space]`** to check/uncheck options, **`[A]`** to select/deselect all, and press **`[Enter]`** to confirm and run!

This interactive utility will guide you through setting up rules for:
1.  **Global Agent Skills**: Configures a global custom skill folder under `~/.agents/skills/anr-detective` (including all reference patterns and fix strategies).
2.  **Gemini / Antigravity**: Configures a global custom skill folder under `~/.gemini/antigravity/skills/anr-detective` (including all reference patterns and fix strategies).
3.  **Claude Code**: Configures rules globally at `~/.claude/CLAUDE.md` or locally at `./CLAUDE.md` in your project root.
4.  **GitHub Copilot**: Configures repository-wide rules at `./.github/copilot-instructions.md`.
5.  **Cursor Editor**: Generates or appends rules to `.cursorrules` in your project workspace.
6.  **Windsurf Editor**: Generates or appends rules to `.windsurfrules` in your project workspace.
7.  **Trae Editor**: Configures project-specific rules at `./.trae/rules/project_rules.md`.
8.  **Warp Terminal**: Configures Warp AI codebase rules locally at `./WARP.md`.
9.  **Aider Agent**: Exports custom instructions to `~/.aider.instructions.md`.

---

## 🛠️ Integrating ANR Detective into your Workflow

### With AI Coding Assistants (e.g. Gemini, Claude, Cursor)
This repository includes a fully-formed **AI Agent Skill** in [`SKILL.md`](SKILL.md). You can load this directory or copy the skill instructions into your assistant's system instructions. 

When loaded, you can prompt your assistant:
> *"Scan my current package for any latent ANR risks."*
> 
> *"Here is an ANR trace from my Play Console. Run Diagnose Mode on it and generate the fix."*
> 
> *"Review my BroadcastReceiver inside MyReceiver.kt. Does it require goAsync()?"*

### 🧪 Recommended Verification Pipeline

After applying any async patches recommended by ANR Detective, run these four checks to ensure thread safety:

1.  **Enable StrictMode in Debug Builds:**
    Catch regressions instantly during manual QA by adding this to your `Application.onCreate` or launcher `Activity.onCreate`:
    ```kotlin
    if (BuildConfig.DEBUG) {
        StrictMode.setThreadPolicy(
            StrictMode.ThreadPolicy.Builder()
                .detectAll()
                .penaltyLog()
                .build()
        )
    }
    ```
2.  **Lint Thread Audit:**
    Run `./gradlew lint` and review all `WrongThread` and `MainThread` compiler alerts.
3.  **Trace Thread States with Perfetto / Profiler:**
    Profile CPU usage via Android Studio Profiler or [Perfetto](https://perfetto.dev). Ensure the Main Thread's thread state track remains green (Running) and doesn't sit in orange/red (Blocked/Sleeping) during user interactions.
4.  **Confirm Async Broadcast Boundaries:**
    If using `goAsync()`, make sure `pendingResult.finish()` is strictly called in a `finally` block to prevent leaking wakelocks and causing secondary ANRs.

---

## 📄 License

This repository is licensed under the MIT License. See [LICENSE](LICENSE) for details.
