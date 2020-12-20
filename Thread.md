


Basic Operation performed any Thread API:<br>
1.Instance of Thread Class<br>
2.Instance of Runnable Interface<br>
3.Call Thread.start()<br>

All Thread API Techniques differ by the following ways:<br>

1.Way Thread Class object is created & Runnable implementation is created<br> 
2.Providing Runnable object to Thread class object, so separate thread is created and task could run on it.<br>

|Techniques|Properties|Code|
|----------|----------|----|
|Technique1_ThreadClass|i)Starting thread from same class|new ThreadTask();//Caller Function <br><br>class ThreadTask{<br><br>&nbsp;&nbsp;public void run(){<br>&nbsp;&nbsp;&nbsp;//logic<br>&nbsp;&nbsp;}<br><br>&nbsp;&nbsp;public ThreadTask(){<br>&nbsp;&nbsp;&nbsp;t.start();//Call run() method<br>&nbsp;&nbsp;}<br>}<br>|
|Technique2_ThreadClass|i)Starting Thread from another class<br>ii)It gives more controller of the thread than Technique1<br>|new Thread().start();//Calls run() Function<br><br>class ThreadTask{<br><br>&nbsp;&nbsp;public void run(){<br>&nbsp;&nbsp;&nbsp;//logic<br>&nbsp;&nbsp;}<br><br>&nbsp;&nbsp;public ThreadTask(){<br>&nbsp;&nbsp;}<br>}<br>|
|Technique3_RunnableInterface|i)Its used in fire & forget technique<br>ii)Its called Balistic Threads<br>iii)Its used as we don't want to interact with threads once started<br>Ex: Cache Invalidation in background<br>|new RunnableThread2();//Invoking Constructor function<br><br>class RunnableThread2 implements Runnable{<br>&nbsp;&nbsp; public void run(){<br>&nbsp;&nbsp;&nbsp;&nbsp;//logic<br>&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;public RunnableThread2(){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; new Thread(this).start();//Call run() method<br>&nbsp;&nbsp;&nbsp;}<br>}
|Technique4_RunnableInterface|||