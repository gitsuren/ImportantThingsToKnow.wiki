Without Using completionServiceThreadPool
=========================================
MyWork implements Runnable 

private static final ExecutorService threadPool = createThreadPool();


    private static ExecutorService createThreadPool() {
        // get the thread pool size
        int threadPoolSize = 50;
        if (threadPoolSize <= 0) {
            threadPoolSize = DEFAULT_THREAD_POOL_SIZE;
        }

        // create the thread pool
        ExecutorService executorService = Executors.newFixedThreadPool(threadPoolSize);
        if (executorService instanceof ThreadPoolExecutor) {
            ((ThreadPoolExecutor) executorService).prestartAllCoreThreads();
        }
        return executorService;
    }


Method(){
..myWorkList
try {
            // create the tasks
            List<Callable<Object>> tasks = new ArrayList<Callable<Object>>();
            for (MyWork myWork : myWorkList) {
                tasks.add(Executors.callable(myWork));
            }

            // invoke the tasks
            List<Future<Object>> futures = threadPool.invokeAll(tasks);

            // check for uncaught exceptions (future.get() throws ExecutionException if an uncaught exception occurred in the thread)
            for (Future<?> future : futures) {
                future.get();
            }
        } catch (Exception e) {
        //Do something
        }
	
}    




With Using completionServiceThreadPool
=========================================
MyWork implements Runnable 

private static final CompletionService<Object> completionServiceThreadPool = createCompletionServiceThreadPool();


    private static ExecutorService createCompletionServiceThreadPool() {
        // get the thread pool size
        int threadPoolSize = 50;
        if (threadPoolSize <= 0) {
            threadPoolSize = DEFAULT_THREAD_POOL_SIZE;
        }

        // create the thread pool
		ExecutorService executor = Executors.newFixedThreadPool(threadPoolSize);
		CompletionService<Object> executorCompletionService = new ExecutorCompletionService<Object>(executor);
		if (executorCompletionService instanceof ThreadPoolExecutor) {
		    ((ThreadPoolExecutor) executorCompletionService).prestartAllCoreThreads();
		}

        return executorCompletionService;
    }


Method(){
..myWorkList
try {
            // create the tasks
            //List<Callable<Object>> tasks = new ArrayList<Callable<Object>>();
            for (MyWork myWork : myWorkList) {
                //tasks.add(Executors.callable(myWork));
                 completionServiceThreadPool.submit(Executors.callable(myWork));
            }

            // invoke the tasks
            /* List<Future<Object>> futures = threadPool.invokeAll(tasks);

            // check for uncaught exceptions (future.get() throws ExecutionException if an uncaught exception occurred in the thread)
            for (Future<?> future : futures) {
                future.get();
            }
            */

			 for (MyWork myWork : myWorkList) {
				completionServiceThreadPool.take().get();
			}

            
        } catch (Exception e) {
        //Do something
        }
	
}    