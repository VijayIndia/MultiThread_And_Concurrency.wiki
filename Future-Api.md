**Runnable Vs Callable**:
|Runnable|Callable|
|--------|--------|
|Its Asynchronous|Its synchronous|
|It doesn't return a value |It returns a value|

**Future Object**:

When implementing Callable interface , the response value won't be readily available, so we need to wait for the return value, so we use something like
`        while(!future.isDone());` where future variable is from `Future<Integer> future = executorService.submit(callableTask);`



 
  