**Advantages of Executor API:<br>**
       &nbsp;&nbsp;&nbsp;&nbsp; i)This is an extended version of Threads API,started support from Java 1.5<br>
       &nbsp;&nbsp;&nbsp;&nbsp; ii)ExecutorService uses ThreadPools internally ,so Creation, Reallocation, Waiting of the threads are maintained by Executor service<br>
       &nbsp;&nbsp;&nbsp;&nbsp; iii)Controlling of Thread happens by Executor Servie, no need to deal with Low levels of thread(Thread API)<br>
       &nbsp;&nbsp;&nbsp;&nbsp; iv)Threads can also be allocated Upfront in Executor Service through different ThreadPools<br> 

**Executor Service:<br>**
       &nbsp;&nbsp;&nbsp;&nbsp;i)Only 1 way to execute a Task in Executor Service<br>
       &nbsp;&nbsp;&nbsp;&nbsp;ii)we can pass Thread-level task(extends Thread) or Runnable task(implements Runnable)<br> 
       &nbsp;&nbsp;&nbsp;&nbsp;iii)When no tasks are running and if we need to stop the Executor Service then shutdown() is called , whereas when thread is still running , if we need to stop the Executor service then shutdownNow() is called. 

**Classes Used in Executors Framework:**<br>
|Interface/Class Name|Usage|
|--------------------|-----|
|i)Executor(I)||
|ii)ExecutorService(I)|Lifecycle of Thread|
|iii)Executors(C)||
|iv)Future(I)||


