# ExecutorService Methods in Java

The `ExecutorService` interface provides methods for task submission, batch execution, and lifecycle management. Below is a categorized breakdown:

## **1. Task Submission Methods**
- `Future<?> submit(Runnable task)`  
  Submits a `Runnable` task, returns a `Future` to track completion.
- `<T> Future<T> submit(Callable<T> task)`  
  Submits a `Callable` task, returns a `Future` for the result.
- `<T> Future<T> submit(Runnable task, T result)`  
  Submits a `Runnable`, returns a `Future` with the given `result` after completion.

## **2. Batch Execution (Invoke Methods)**
- `<T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks)`  
  Executes all tasks, returns a list of `Future` objects (waits for all).
- `<T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks, long timeout, TimeUnit unit)`  
  Same as above, but with a timeout.
- `<T> T invokeAny(Collection<? extends Callable<T>> tasks)`  
  Executes all, returns the result of the first successful task (cancels others).
- `<T> T invokeAny(Collection<? extends Callable<T>> tasks, long timeout, TimeUnit unit)`  
  Same as above, but with a timeout.

## **3. Executor Lifecycle Management**
- `void shutdown()`  
  Graceful shutdown: finishes pending tasks but rejects new ones.
- `List<Runnable> shutdownNow()`  
  Forceful shutdown: attempts to stop running tasks, returns queued tasks.
- `boolean isShutdown()`  
  Returns `true` if the executor is shutting down or terminated.
- `boolean isTerminated()`  
  Returns `true` if all tasks completed after shutdown.
- `boolean awaitTermination(long timeout, TimeUnit unit)`  
  Blocks until termination or timeout.

## **Example Usage**
```java
ExecutorService executor = Executors.newFixedThreadPool(4);

// Submit a single task
Future<String> future = executor.submit(() -> "Result");

// Batch execution
List<Callable<String>> tasks = List.of(() -> "Task1", () -> "Task2");
List<Future<String>> results = executor.invokeAll(tasks);

// Shutdown
executor.shutdown();
if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
    executor.shutdownNow();
}
```
### Key Notes

Use submit() for single tasks, invokeAll()/invokeAny() for batches.

Always call shutdown() to avoid resource leaks.

Future objects allow cancellation and result retrieval.