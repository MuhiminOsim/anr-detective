# ANR Patterns Reference

Detailed code signatures and explanations for every ANR pattern Claude should recognize.

---

## 1. Input Dispatch Timeout (5 seconds)

The most common ANR. The system sends a touch or key event to the app's window, but the main thread doesn't process it within 5 seconds.

### Trace signature
```
"main" prio=5 tid=1 Blocked / Sleeping / Native
  at android.os.MessageQueue.nativePollOnce(Native Method)   ← waiting for messages (usually fine)
  OR
  at java.io.FileInputStream.read(FileInputStream.java)      ← I/O blocking
  OR
  at java.lang.Object.wait(Native Method)                    ← waiting on a lock
```

### Common causes
- File read/write in `onCreate`, `onResume`, `onClick`
- Network call not offloaded to a thread
- Heavy computation (parsing, sorting, image processing) on the main thread
- Waiting on a `CountDownLatch`, `Future.get()`, or `synchronized` block held by another thread

---

## 2. Broadcast Timeout

`onReceive()` must complete within **10 seconds** (foreground) or **60 seconds** (background). The entire method call including any synchronous work must finish in time.

### Logcat signature
```
ANR in com.example.app
Reason: Broadcast of Intent { act=android.intent.action.BOOT_COMPLETED ... }
```

### Trace signature
Main thread stuck inside `BroadcastReceiver.onReceive()`.

### Common causes
- Database query or file I/O inside `onReceive()`
- Starting a `Service` and waiting for it synchronously
- Heavy initialization logic triggered by BOOT_COMPLETED

### Fix hint
Use `goAsync()` to get a `PendingResult`, do work on a background thread, then call `pendingResult.finish()`.

---

## 3. Service Timeout

- **Foreground service**: 20 seconds for `onCreate` + `onStartCommand`
- **Background service**: 200 seconds
- The service must call `startForeground()` within 5 seconds if declared as foreground

### Logcat signature
```
ANR in com.example.app
Reason: executing service com.example.app/.MyService
```

### Common causes
- Heavy initialization in `onCreate`
- Synchronous network or DB call in `onStartCommand`
- Forgetting to call `startForeground()` quickly enough in a foreground service

---

## 4. ContentProvider Timeout (10 seconds)

The `ContentProvider.onCreate()` is called on the main thread and must complete within 10 seconds.

### Common causes
- Database migration or initialization in `onCreate`
- Reading from files to populate an in-memory cache

---

## 5. Deadlock

Two or more threads each hold a lock the other needs, causing all of them to block forever. The main thread can be one of them.

### Trace signature
```
"main" prio=5 tid=1 Blocked
  - waiting to lock <0x12345678> held by thread 12

"Thread-12" prio=5 tid=12 Blocked
  - waiting to lock <0x87654321> held by thread 1 (main)
```

### How to detect
1. Find what lock the main thread is waiting for
2. Find which thread holds that lock
3. Check if that thread is waiting for a lock the main thread holds
4. Repeat (can be a chain of 3+ threads)

---

## 6. Binder / IPC Timeout

Synchronous Binder calls cross process boundaries. If the receiving process is slow or dead, the calling thread blocks. When this happens on the main thread, it causes an ANR.

### Trace signature
```
"main" prio=5 tid=1 Native
  at android.os.BinderProxy.transactNative(Native Method)
  at android.os.BinderProxy.transact(Binder.java:...)
```

### Common causes
- Calling into a system service on the main thread (e.g., `PackageManager`, `WindowManager`, heavy `getSystemService` usage)
- Calling a bound service synchronously on the main thread
- The remote process (system server or bound service) is itself slow or deadlocked

---

## 7. Lock Contention

A `synchronized` block or `ReentrantLock` on the main thread waits while another thread holds the lock.

### Code signatures to flag
```java
// Java
synchronized (this) { ... }           // in an Activity/Service lifecycle method
synchronized (SomeClass.LOCK) { ... }

// Kotlin
@Synchronized fun someMethod() { ... }  // in a lifecycle method
```

### How to verify
Check the trace: main thread shows `"Blocked"` status and `"waiting to lock <addr> held by thread N"`.

---

## 8. Main Thread I/O — Code Signatures

### File I/O (flag these anywhere in main-thread-reachable code)
```java
new FileInputStream(...)
new FileOutputStream(...)
file.readBytes() / file.readText()     // Kotlin extensions
BufferedReader(FileReader(...))
FileUtils.copyFile(...)
```

### SharedPreferences (synchronous)
```java
prefs.commit()    // ❌ synchronous — use apply() instead
```

### Database
```java
db.rawQuery(...)         // without Loader/coroutine
cursor.moveToFirst()     // when called synchronously on main thread
Room.databaseBuilder(...).build()  // in onCreate without .allowMainThreadQueries() (which is itself a smell)
```

### Network
```java
URL url = new URL("https://...");
HttpURLConnection conn = (HttpURLConnection) url.openConnection();  // ❌
okHttpClient.execute(request)   // ❌ synchronous OkHttp call
```

---

## 9. BroadcastReceiver goAsync Pattern

When `onReceive()` needs more than a few milliseconds:

```kotlin
class MyReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val pendingResult = goAsync()  // ← tell system we need more time
        CoroutineScope(Dispatchers.IO).launch {
            try {
                doHeavyWork()
            } finally {
                pendingResult.finish()  // ← MUST be called or system ANRs anyway
            }
        }
    }
}
```

---

## 11. No-Focused-Window ANR (5 seconds)

A subtype of Input Dispatch ANR. Key events (not touch) need a focused window target. If none exists, the system raises a no-focused-window ANR.

### Common causes
1. **App too slow to draw the first frame** — heavy `onCreate()` or `Application.onCreate()` delays rendering past 5 seconds
2. **Window flagged as not focusable** — `FLAG_NOT_FOCUSABLE` set on the window

### Code signature to flag in scan
```kotlin
window.addFlags(WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE)
// ❌ Prevents window from receiving key/button events
```

### Fix
Remove `FLAG_NOT_FOCUSABLE` unless intentionally building a HUD/overlay window. For the slow first-frame variant, optimize `Application.onCreate()` and `Activity.onCreate()`.

---

## 12. Slow Job Response ANR

`JobService.onStartJob()` and `onStopJob()` are called on the **main thread**. If the main thread is busy and can't respond in time, or if heavy work is done synchronously inside these methods, a Slow Job Response ANR occurs.

### Code signatures to flag
```kotlin
class MyJobService : JobService() {
    override fun onStartJob(params: JobParameters): Boolean {
        doHeavyWork()  // ❌ runs on main thread
        return false
    }
}
```

### Logcat signature
```
ANR in com.example.app
Reason: No response to onStartJob  (or onStopJob)
```

### Fix
```kotlin
class MyJobService : JobService() {
    private val jobScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onStartJob(params: JobParameters): Boolean {
        jobScope.launch {
            doHeavyWork()
            jobFinished(params, false)  // signal completion
        }
        return true  // ← true = async, system waits for jobFinished()
    }

    override fun onStopJob(params: JobParameters): Boolean {
        jobScope.cancel()
        return true  // reschedule
    }
}
```

Also ensure `setNotification()` is called as early as possible if the job is an expedited job — don't do heavy work before calling it.

StrictMode doesn't cause ANRs directly, but its violations are early warnings. If logcat shows:
```
D/StrictMode: StrictMode policy violation; ~duration=143 ms: ...
```
Any of these that creep above ~100ms on slower devices can tip into ANR territory.
---

## 10. StrictMode Violations as ANR Precursors

StrictMode doesn't cause ANRs directly, but its violations are early warnings. If logcat shows:
```
D/StrictMode: StrictMode policy violation; ~duration=143 ms: ...
```
Any of these that creep above ~100ms on slower devices can tip into ANR territory.
