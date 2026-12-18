# kotlin_notes


Core Kotlin Concepts

1. What is the difference between val and const val?
• val (Read-only at runtime): The value is assigned at runtime and cannot be reassigned. However, if it points to a mutable object (like a MutableList), the contents of that object can still change.
• const val (Compile-time constant): The value must be known at compile time and can only hold primitive types or String. It is inlined by the compiler, eliminating field-access overhead.
2. How do lateinit and by lazy differ?

Feature	lateinit	by lazy
Mutability
	Used only with var	Used only with val
Data Types
	Non-nullable, non-primitive types only	Any type (including primitives and nullables)
Initialization
	Must be initialized manually before first use	Initialized automatically on first access
Thread Safety
	Not thread-safe by default	Thread-safe by default (LazyThreadSafetyMode.SYNCHRONIZED)

3. What are Sealed Classes and Sealed Interfaces, and why use them in Android?
A sealed class (or interface) restricts the class hierarchy so that all direct subclasses are known at compile time.
• Android Use Case: Representing UI states (Loading, Success(val data), Error(val message)) or navigation events. When used inside a when expression, the compiler enforces exhaustive handling without needing an else branch.
4. What do inline, noinline, crossinline, and reified do?
• inline: Copies the function's bytecode directly to the call site, avoiding object allocation overhead for higher-order functions and lambdas.
• noinline: Excludes a specific lambda parameter from being inlined inside an inline function (useful if you need to store the lambda in a variable or pass it to another non-inline function).
• crossinline: Prevents a lambda passed to an inline function from using non-local returns (exiting the enclosing function).
• reified: Used with inline functions to preserve generic type information at runtime (bypassing JVM type erasure), enabling checks like T::class.java.
5. Briefly summarize Kotlin Scope Functions (let, run, with, apply, also).
• let (it, returns lambda result): Null-safety checks (obj?.let { ... }) and scoping local variables.
• apply (this, returns context object): Object configuration (e.g., setting up an Intent or AlertDialog.Builder).
• also (it, returns context object): Side effects like logging or validation without altering the object chain.
• run (this, returns lambda result): Object configuration combined with computing a result.
• with (this, returns lambda result): Non-extension function used to group multiple calls on an already initialized object.

Coroutines & Asynchronous Programming

6. What is the difference between launch and async?
• launch: Starts a "fire-and-forget" coroutine and returns a Job. Exceptions are propagated immediately to the parent scope (or handled via CoroutineExceptionHandler).
• async: Starts a coroutine that computes a result and returns a Deferred<T>. You retrieve the result using .await(), which is also where exceptions are thrown. Used for running parallel tasks and combining their outputs.
7. Compare Dispatchers.Main, Dispatchers.IO, and Dispatchers.Default.
• Dispatchers.Main: Runs on the Android main UI thread. Used for updating UI and lightweight operations.
• Dispatchers.IO: Optimized for blocking disk and network I/O operations (backed by an elastic thread pool of up to 64 threads).
• Dispatchers.Default: Optimized for CPU-intensive work like sorting large lists, parsing JSON, or complex calculations (thread pool size equals CPU core count).
8. What is the difference between coroutineScope and supervisorScope?
• coroutineScope: Follows standard structured concurrency—if one child coroutine fails with an exception, it cancels all sibling coroutines and propagates the failure upward.
• supervisorScope: Uses a SupervisorJob—a failure in one child coroutine does not cancel its siblings or the parent. Ideal for independent UI components (e.g., loading separate dashboard widgets).

Kotlin Flow & Android Architecture

9. What is the difference between Cold Flow and Hot Flow (StateFlow / SharedFlow)?
• Cold Flow (flow { ... }): Does not emit values until a terminal operator (like .collect()) is called. Each collector gets its own independent execution stream.
• Hot Flow (StateFlow & SharedFlow): Emits values regardless of whether there are active collectors.
	• StateFlow: Always holds a single latest value (requires an initial value), conflates updates, and emits only when the value changes (distinctUntilChanged behavior). Ideal for ViewModel UI state.
	• SharedFlow: Configurable replay cache, does not require an initial value, and emits all values to subscribers. Ideal for one-time events (e.g., showing a Snackbar or navigating).
10. Why should you collect Flows using repeatOnLifecycle(Lifecycle.State.STARTED) instead of lifecycleScope.launch?
lifecycleScope.launch continues collecting upstream flows even when the app goes into the background (until onDestroy), wasting CPU and network resources. repeatOnLifecycle(Lifecycle.State.STARTED) automatically cancels the collection coroutine when the UI moves to ON_STOP and restarts it when it returns to ON_START.
