# Fix Strategies Reference

Canonical before/after fix patterns for every ANR type. Kotlin-first; Java alternatives provided where needed.

---

## 1. Move I/O / Network off Main Thread

### Kotlin — Coroutines (preferred)

```kotlin
// ❌ Before
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val data = File(filesDir, "config.json").readText()  // blocks main thread
        setupUI(data)
    }
}

// ✅ After
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycleScope.launch {
            val data = withContext(Dispatchers.IO) {
                File(filesDir, "config.json").readText()
            }
            setupUI(data)  // back on main thread automatically
        }
    }
}
```

### Java — ExecutorService + Handler

```java
// ✅ Java alternative
ExecutorService executor = Executors.newSingleThreadExecutor();
Handler mainHandler = new Handler(Looper.getMainLooper());

executor.execute(() -> {
    String data = readFileSync();          // runs on background thread
    mainHandler.post(() -> setupUI(data)); // post result back to main
});
```

---

## 2. Network Call Fix

### Kotlin — Coroutines + Retrofit / OkHttp

```kotlin
// ❌ Before (synchronous on main thread)
val response = okHttpClient.newCall(request).execute()

// ✅ After (with Retrofit + suspend fun)
// In ViewModel:
viewModelScope.launch {
    val result = withContext(Dispatchers.IO) {
        apiService.fetchData()  // suspend fun or wrapped call
    }
    _uiState.value = result
}

// ✅ After (raw OkHttp async)
okHttpClient.newCall(request).enqueue(object : Callback {
    override fun onResponse(call: Call, response: Response) {
        runOnUiThread { updateUI(response) }
    }
    override fun onFailure(call: Call, e: IOException) {
        runOnUiThread { showError(e) }
    }
})
```

---

## 3. Room Database Fix

```kotlin
// ❌ Before
val users = userDao.getAll()  // synchronous, called from Activity

// ✅ After — suspend DAO function
@Dao
interface UserDao {
    @Query("SELECT * FROM users")
    suspend fun getAll(): List<User>  // add suspend keyword
}

// In ViewModel:
viewModelScope.launch {
    val users = userDao.getAll()  // now safe — runs on IO dispatcher automatically
    _users.value = users
}
```

---

## 4. SharedPreferences — commit() → apply()

```kotlin
// ❌ Before
prefs.edit()
    .putString("key", value)
    .commit()    // synchronous write to disk

// ✅ After
prefs.edit()
    .putString("key", value)
    .apply()     // asynchronous — no main thread blocking
```

For data that truly needs to be confirmed written (e.g., before process death), use DataStore instead:
```kotlin
// DataStore (modern replacement for SharedPreferences)
val Context.dataStore by preferencesDataStore("settings")

suspend fun saveKey(value: String) {
    context.dataStore.edit { prefs ->
        prefs[KEY] = value
    }
}
```

---

## 5. BroadcastReceiver — goAsync Fix

```kotlin
// ❌ Before
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        initializeDatabase(context)  // slow — causes ANR
    }
}

// ✅ After
class BootReceiver : BroadcastReceiver() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onReceive(context: Context, intent: Intent) {
        val pendingResult = goAsync()
        scope.launch {
            try {
                initializeDatabase(context)
            } finally {
                pendingResult.finish()  // critical — always call this
            }
        }
    }
}
```

---

## 6. Service — Move Heavy Work to Background

```kotlin
// ❌ Before
class SyncService : Service() {
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        syncAllData()  // heavy — ANR risk
        return START_STICKY
    }
}

// ✅ After — CoroutineScope inside Service
class SyncService : Service() {
    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        serviceScope.launch {
            syncAllData()
            stopSelf(startId)
        }
        return START_STICKY
    }

    override fun onDestroy() {
        serviceScope.cancel()  // ⚠️ REQUIRED — cancels all coroutines and prevents leaks
        super.onDestroy()
    }
}
// NOTE: Always cancel a manual CoroutineScope in onDestroy(). Forgetting this leaks
// coroutines that outlive the Service, and can cause crashes or unexpected behavior.
```

---

## 7. Deadlock Fix

Deadlocks require structural changes — no simple one-line fix. Strategies:

### Option A: Lock ordering (if both locks are needed)
Always acquire locks in the same order across all threads:
```kotlin
// Both threads must acquire lockA before lockB — never the reverse
synchronized(lockA) {
    synchronized(lockB) {
        // critical section
    }
}
```

### Option B: Use a single lock (if both protect related data)
```kotlin
// Merge the two synchronized objects into one
val lock = Any()
synchronized(lock) {
    // access both resources here
}
```

### Option C: Use concurrent data structures
```kotlin
// Replace synchronized collections with thread-safe alternatives
val map = ConcurrentHashMap<String, String>()
val list = CopyOnWriteArrayList<Item>()
```

### Option D: Use coroutines / Mutex instead of synchronized
```kotlin
val mutex = Mutex()
suspend fun safeOperation() {
    mutex.withLock {
        // only one coroutine at a time
    }
}
```

---

## 8. Binder / IPC Call Fix

Move synchronous Binder calls off the main thread:

```kotlin
// ❌ Before
class MainActivity : AppCompatActivity() {
    override fun onCreate(...) {
        val pm = packageManager
        val apps = pm.getInstalledApplications(0)  // can be slow IPC
        displayApps(apps)
    }
}

// ✅ After
class MainActivity : AppCompatActivity() {
    override fun onCreate(...) {
        lifecycleScope.launch {
            val apps = withContext(Dispatchers.IO) {
                packageManager.getInstalledApplications(0)
            }
            displayApps(apps)
        }
    }
}
```

---

## 9. CountDownLatch / Future.get() on Main Thread

```kotlin
// ❌ Before
val latch = CountDownLatch(1)
Thread { doWork(); latch.countDown() }.start()
latch.await()  // blocks main thread

// ✅ After — just use a coroutine
lifecycleScope.launch {
    val result = withContext(Dispatchers.IO) { doWork() }
    handleResult(result)
}
```

---

## 10. Application.onCreate() — Lazy Initialization

Heavy work in `Application.onCreate()` delays app startup and can ANR before the first Activity appears.

```kotlin
// ❌ Before
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        HeavySdk.initialize(this)  // 3 seconds of I/O
        Analytics.init(this)
    }
}

// ✅ After — defer non-critical init
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // Only truly critical, fast init here
        CrashReporter.init(this)

        // Defer everything else
        MainScope().launch {
            withContext(Dispatchers.IO) {
                HeavySdk.initialize(this@MyApp)
                Analytics.init(this@MyApp)
            }
        }
    }
}
```

---

## General Checklist After Applying Fixes

1. Add StrictMode in debug builds to catch regressions:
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

2. Run Android Lint: `./gradlew lint` — look for `WrongThread` and `MainThread` warnings

3. Profile with Android Studio's CPU profiler — look for long frames on the main thread (> 16ms causes jank; > 5000ms causes ANR)

4. Use `adb shell am set-debug-app -w com.your.package` to force StrictMode penalties to crash the app in testing

---

## 11. JobService — Dispatch Work Immediately

`onStartJob()` and `onStopJob()` run on the main thread. Return `true` immediately and do all work on a background thread.

```kotlin
// ❌ Before
class SyncJobService : JobService() {
    override fun onStartJob(params: JobParameters): Boolean {
        syncData()  // blocks main thread
        return false
    }
    override fun onStopJob(params: JobParameters): Boolean = false
}

// ✅ After
class SyncJobService : JobService() {
    private val jobScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onStartJob(params: JobParameters): Boolean {
        jobScope.launch {
            syncData()
            jobFinished(params, /* needsReschedule= */ false)
        }
        return true  // true = async, don't release wakelock yet
    }

    override fun onStopJob(params: JobParameters): Boolean {
        jobScope.cancel()
        return true  // true = reschedule
    }
}
```

---

## 12. BroadcastReceiver — registerReceiver with Handler (Alternative to goAsync)

For receivers registered in code (not manifest), you can run them entirely off the main thread:

```kotlin
// ✅ Run receiver on a dedicated background thread — no goAsync() needed
val handlerThread = HandlerThread("ReceiverThread").also { it.start() }
val backgroundHandler = Handler(handlerThread.looper)

context.registerReceiver(
    myReceiver,
    IntentFilter(Intent.ACTION_MY_ACTION),
    null,           // broadcastPermission
    backgroundHandler  // handler — receiver runs on this thread
)

// Remember to unregister and quit the HandlerThread in onDestroy/onPause:
context.unregisterReceiver(myReceiver)
handlerThread.quitSafely()
```

This is simpler than `goAsync()` for receivers that don't need `PendingResult.finish()`.
