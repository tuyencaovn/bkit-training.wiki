# Introduction to Multithreading

* What is a thread? How does it differ from a process?

* Advantages and use cases of multithreading.

# Thread Lifecycle![https://www.baeldung.com/wp-content/uploads/2018/02/Life_cycle_of_a_Thread_in_Java.jpg](https://www.baeldung.com/wp-content/uploads/2018/02/Life_cycle_of_a_Thread_in_Java.jpg)

> NEW – a newly created thread that has not yet started the execution

> RUNNABLE – either running or ready for execution but it’s waiting for resource allocation

> BLOCKED – waiting to acquire a monitor lock to enter or re-enter a synchronized block/method

> WAITING – waiting for some other thread to perform a particular action without any time limit

> TIMED_WAITING – waiting for some other thread to perform a specific action for a specified period

> TERMINATED – has completed its execution

* Different states: New, Runnable, Running, Blocked, Waiting, and Terminated.

* State transitions and triggers.

# Creating and Managing Threads

* Threads can be created by using two mechanisms : 

> - Extending the Thread class 

> - Implementing the Runnable Interface

* Thread class and Runnable interface.

* Starting threads using the start() method.

* Stopping threads gracefully.

# Thread Priority

* Priorities in threads is a concept where each thread is having a priority which in layman’s language one can say every object is having priority here which is represented by numbers ranging from 1 to 10. 

> The default priority is set to 5 as expected.

> Minimum priority is set to 1.

> Maximum priority is set to 10.

> If two threads have the same priority then we can’t expect which thread will execute first. It depends on the thread scheduler’s algorithm(Round-Robin, First Come First Serve, etc)

> If we are using thread priority for thread scheduling then we should always keep in mind that the underlying platform should provide support for scheduling based on thread priority.

* Impact of priorities on thread scheduling.

# Synchronization

* Why use Java Synchronization?

Java Synchronization is used to make sure by some synchronization method that only one thread can access the resource at a given point in time. 

* Java Synchronized Blocks
```java
// Only one thread can execute at a time. 
// sync_object is a reference to an object
// whose lock associates with the monitor. 
// The code is said to be synchronized on
// the monitor object
synchronized(sync_object)
{
   // Access shared variables and other
   // shared resources
}
```

* Thread synchronization types:

1. Mutual Exclusive
> Synchronized method.

> Synchronized block.

> Static synchronization.

2. Cooperation (Inter-thread communication in Java)

[https://www.geeksforgeeks.org/synchronization-in-java/](https://www.geeksforgeeks.org/synchronization-in-java/)

# Inter-thread Communication
Inter-thread communication in Java is a mechanism in which a thread is paused running in its critical section and another thread is allowed to enter (or lock) in the same critical section to be executed.


* **wait():** It tells the calling thread to give up the lock and go to sleep until some other thread enters the same monitor and calls notify().
* **notify():** It wakes up one single thread called wait() on the same object. It should be noted that calling notify() does not give up a lock on a resource.
* **notifyAll():** It wakes up all the threads called wait() on the same object.

![https://media.geeksforgeeks.org/wp-content/uploads/20211216134207/imagereedit3.jpg](https://media.geeksforgeeks.org/wp-content/uploads/20211216134207/imagereedit3.jpg)


# Thread-local Variables - pending

* ThreadLocal class and its significance.

* Scenarios where thread-local variables can be useful.

# Thread Pools

![https://images.viblo.asia/2d71e751-0beb-4c90-8140-b1eb6cfe7dfc.png](https://images.viblo.asia/2d71e751-0beb-4c90-8140-b1eb6cfe7dfc.png)

* Risks in using Thread Pools
> Deadlock : While deadlock can occur in any multi-threaded program, thread pools introduce another case of deadlock, one in which all the executing threads are waiting for the results from the blocked threads waiting in the queue due to the unavailability of threads for execution.

> Thread Leakage :Thread Leakage occurs if a thread is removed from the pool to execute a task but not returned to it when the task completed. As an example, if the thread throws an exception and pool class does not catch this exception, then the thread will simply exit, reducing the size of the thread pool by one. If this repeats many times, then the pool would eventually become empty and no threads would be available to execute other requests.

> Resource Thrashing :If the thread pool size is very large then time is wasted in context switching between threads. Having more threads than the optimal number may cause starvation problem leading to resource thrashing as explained.

* Different thread pool types: Cached, Fixed, Scheduled, and Work-stealing.

# Concurrency Utilities - pending

* Locks: ReentrantLock, ReadWriteLock.

* Semaphores, CountDownLatch, CyclicBarrier, and Exchanger.

* Concurrent collections: CopyOnWriteArrayList, ConcurrentHashMap, etc.

# Thread Safety and Immutable Classes - pending
[https://www.baeldung.com/java-thread-safety](https://www.baeldung.com/java-thread-safety)
* Understanding immutability and its importance in thread safety.

* Strategies for creating immutable classes.

# Daemon Threads

* Properties of Java Daemon Thread
> No Preventing JVM Exit: Daemon threads cannot prevent the JVM from exiting when all user threads finish their execution. If all user threads complete their tasks, the JVM terminates itself, regardless of whether any daemon threads are running.

> Automatic Termination: If the JVM detects a running daemon thread, it terminates the thread and subsequently shuts it down. The JVM does not check if the daemon thread is actively running; it terminates it regardless.

> Low Priority: Daemon threads have the lowest priority among all threads in Java.

* Difference between user threads and daemon threads.

* Daemon vs. User Threads
> Priority: When only daemon threads remain in a process, the JVM exits. This makes sense because when only daemon threads are running, there is no need for a daemon thread to provide a service to another thread.

> Usage: Daemon threads are primarily used to provide background support to user threads. They handle tasks that support the main execution without interfering with the user’s operations.

* Use cases for daemon threads: Garbage Collection (GC), File Cleanup, ...



# Thread Group and UncaughtExceptionHandler
* ThreadGroup creates a group of threads. It offers a convenient way to manage groups of threads as a unit. This is particularly valuable in situation in which you want to suspend and resume a number of related threads.

> The thread group form a tree in which every thread group except the initial thread group has a parent.

> A thread is allowed to access information about its own thread group but not to access information about its thread group’s parent thread group or any other thread group.

* Handling uncaught exceptions in threads
> The java.lang.ThreadGroup.uncaughtException() method is called by the Java Virtual Machine when a thread in this thread group stops because of an uncaught exception, and the thread does not have a specific Thread.UncaughtExceptionHandler installed.


# Modern Concurrency with Java - pending

* Java's Fork/Join framework.

* CompletableFuture for asynchronous programming.

* The Parallel Streams API.

# Thread Dump Analysis - pending

* How to take and analyze thread dumps.

* Identifying and resolving common issues like deadlocks and resource contention.

# Performance and Profiling - pending

* Tools for profiling multithreaded applications.

* Best practices and common pitfalls.

# Challenges in Multithreading - pending

* Race conditions, memory visibility issues, and atomic operations.

* The volatile keyword and Atomic classes.

# Modern Multithreading Libraries - pending

* Introduction to libraries/frameworks like Quasar, Akka, and RxJava.

# Advanced Topics - pending

* Green threads vs. native threads.

* Hardware level multithreading (SMT/Hyper-Threading).

* Thread sanitizers and other debugging tools.