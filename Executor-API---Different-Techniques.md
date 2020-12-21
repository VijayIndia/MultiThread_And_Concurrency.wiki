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
|i)Executor(I)|Decouples Task Creation step from Thread creation and running steps|
|ii)ExecutorService(I)|Lifecycle to the Executors<br>init phase-<br>service phase-<br>&nbsp;&nbsp;&nbsp;&nbsp;i)submit(Callable)-return value,<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)submit(Runnable)-return void<br> destruction phase-<br>&nbsp;&nbsp;&nbsp;&nbsp;i)shutdown()-Stop the Executor service when no tasks is running<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)shutdownNow()-Stop the Executor service when pending task is running,it will also provide the list of pending tasks |
|iii)Executors(C)|i)newFixedThreadPool()<br>ii)newCachedThreadPool()-<br>iii)newSingleThreadExecutor()<br>&nbsp;&nbsp;&nbsp;&nbsp;<br>iv)newSingleThreadScheduledExecutor()<br>&nbsp;&nbsp;&nbsp;&nbsp;a)Run Tasks with a Scheduled delay(using 1 thread)<br>&nbsp;&nbsp;&nbsp;&nbsp;b)Run Tasks periodically scheduled(using 1 thread))|
|iv)Future(I)|i)get():<br>&nbsp;&nbsp;&nbsp;&nbsp;a)Returning the value from the callable task<br>&nbsp;&nbsp;&nbsp;&nbsp;b)Blocks the get() till the task has returned value<br>ii)isDone()-check whether a particular task is done<br>|


|PoolName|Properties|Example|
|--------|----------|-------|
|FixedThreadPool|Number of Thread is defined by<br> Custom Input provided by user|ExecutorService exec = Executors.newFixedThreadPool(3);<br>for(int k=0;k<10;k++) {<br>&nbsp;&nbsp;&nbsp;&nbsp;exec.submit(new LoopTaskA());<br>}<br><br><br>class LoopTaskA implements Runnable{<br>&nbsp;&nbsp;&nbsp;&nbsp;public void run() {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//logic<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}|
|CachedThreadPool|i)When every thread is busy & no thread is readily available for a task.<br>ii)Create new Thread for that task whenever needed<br>iii)There is no Queue to store tasks, whenever a task is assigned it will be immediately executed|ExecutorService exec = Executors.newCachedThreadPool();<br>for(int k=0;k<10;k++) {<br>&nbsp;&nbsp;&nbsp;&nbsp;exec.submit(new LoopTaskA());<br>}<br><br><br>class LoopTaskA implements Runnable{<br>&nbsp;&nbsp;&nbsp;&nbsp;public void run() {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//logic<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}|
|SingleThreadExecutor|a)Tasks will be stored in the TaskQueue<br>b)Only 1 thread will process those tasks (1 by 1)(i.e its kindof like single thread)  in FIFO order|ExecutorService exec = Executors.newSingleThreadExecutor();<br>for(int k=0;k<10;k++) {<br>&nbsp;&nbsp;&nbsp;&nbsp;exec.submit(new LoopTaskA());<br>}<br><br><br>class LoopTaskA implements Runnable{<br>&nbsp;&nbsp;&nbsp;&nbsp;public void run() {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//logic<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}|