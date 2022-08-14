**True Parallelism Vs Logical Parallelism:**<br>

|True Parallelism|Logical Parallelism|
|----------------|-------------------|
|i)1 Thread = 1 cpu core .<br> where available 1 Thread per core is actively used to perform work without interruption is called as <B>True Parallelism</B> |i)Example: 2 Thread for 1 cpu core, <br> so here cpu time(1 core) is sliced between 2 threads.<br> Similarly CPU time is sliced between n number of threads is called as **Logical Parallelism**.<br>  |
|||


**Preferred Approach of Thread Class vs Runnable Interface :**<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;             Implementing Runnable interface is the preferred approach.As extending thread is not adding any functionality to that class, its only used for running the thread, so we can use it for Runnable instead of thread.<br>

**Thread Creation is Costly:**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Thread creation is costly because we need to create a separate stack, its own registers copy which is needed for context switching.<br>

**Executor Service :**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Executor Service internally uses blocked Queue.<br>
 
**Interrupted Exception:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When a thread is in blocked state and interrupted , then interrupted Exception is thrown<br>

**Thread stop vs Interrupted:**<br>
Thread stop shouldn't be used as it stops abruptly, whereas Thread.interrupted() should be used as it requests thread to stop on its own.<br> 

**Stages of Thread:**<br>
|Stage|Thread action|
|-----|-------------|
|New|When a thread is created|
|Runnable - Ready state|When a thread is waiting for CPU allocation.<br> When a thread is allocated 5 min of CPU time but it completed processing in 1 min.<br> It has Thread.yield() method which thread will use to hand over cpu cycle to some other thread<br>|
|Runnable - Runnable state|When a thread has CPU allocated and processing the data|
|Timed Waiting|wait(millis),join(millis),sleep(millis)|
|Waiting|wait() or join() method |
|Blocked|Waiting for lock over the object|
|Terminated|Thread Exited or terminated|

![ThreadStates](https://user-images.githubusercontent.com/15185122/184542957-1ceb0526-f9d0-430b-8d78-c356d9473de2.png)

**Daemon Thread and its usage:**<br>
i)The main purpose of it is to run a thread in background.<br>
ii)its mostly used for Garbage collection and statistics analytics.<br>
iii)It allows the JVM to exit the application , if only daemon threads are running and all other threads have exited.<br> 



