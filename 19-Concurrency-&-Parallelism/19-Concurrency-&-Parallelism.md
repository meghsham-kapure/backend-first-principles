# Concurrency and Parallelism

## Why do all backend web servers support concurrent requests?

- A backend web server receives multiple requests and must process them at the same time. If requests are handled sequentially, serving all of them can take a long time, because every request has to be routed to the endpoint logic, have its payload deserialized and validated, be processed by the endpoint's logic, and, if required, modify data in the database or call external services. All of these steps execute sequentially and block the request until each step returns a value or control. While the server waits for an external service to respond, the processor stays idle, and every other request stays in the queue until the requests ahead of it are processed. These waiting requests can build up into a large pool of pending requests. That is why each request is handled concurrently: it avoids pending requests and keeps the production server responsive.

- For example, on average, if one request takes about 150-200ms to process, a request with 10 requests ahead of it can take 1500-2000ms just to start processing, and the wait grows as the number of external operations increases and the request pool grows. Also, a modern CPU can process about 3 million instructions per ms, so if a database call takes 50ms, approximately 150 million potential instructions are wasted on idle time. A service can make 3-5 external service calls to process a single request, and in that case the CPU and other hardware can stay idle for 80-90% of the time.

- To solve these problems, we can use concurrency and parallelism techniques and mechanisms, which optimize and speed up request processing.

- So to solve these we can use Concurrency and Parallelism techniques and mechanism which optimizes and fastens the request processing.
-

## Terminologies

![Concurrency & Parallelism](./reference-images/concurrency-&-parallelism.png)

### 1. Concurrency

- Concurrency is the process of handling multiple things at once by splitting and sharing hardware utilization time among the tasks being processed. Concurrency does multiple things at once through code.

#### Implementation of concurrent systems

In a concurrent system, a process running on the CPU does not run from start to end. Instead, the scheduler assigns it a time slice in which it can run on the CPU and access other hardware resources.

- A ready thread waits in the ready queue until the scheduler gives it a time slice.

- The thread runs until its time slice expires or it gets blocked by an external call, such as disk I/O or a network request, and waits for the result.

- The scheduler then suspends the thread and saves its progress data (registers, program counter, stack pointer) into memory. This saved state is called its context.

- The CPU is assigned to another ready thread by loading that thread's saved context. This is called a context switch.

- A blocked thread returns to the ready queue only when the awaited result arrives.

- When the thread gets its next time slice, its saved context is loaded again and it resumes from where it left off.
-

### 2. Parallelism

- Parallelism is process of handling multiple things at once by splitting hardware resources support for each things getting processed. Parallelism handles dealing multiple things at once through using multiple resources.

#### Implementation of parallel systems

In a parallel system, the work of a single process is divided into smaller parts, and each part is assigned to a separate CPU core so that the parts run at the same time and the work finishes faster.

- The process divides its work into independent parts.

- The process creates multiple threads, and each thread is given one part of the work.

- Each thread is assigned to a separate CPU core.

- Each core has its own registers, program counter, and stack pointer, so it executes its thread independently of the other cores.

- All threads run at the same time, so the total time is close to the time of the longest part instead of the sum of all parts.

- Threads share the same process memory, so access to shared data must be synchronized, for example with locks.

- When all threads finish their parts, their results are combined into the final result of the process.

### CPU bound task

- A task is CPU bound when its speed is limited by the processing power of the CPU. It spends most of its time doing computation, such as calculations, encryption, or image processing, so a faster CPU or more cores makes it finish sooner.

- CPU bound tasks benefit from parallelism, because dividing the computation across multiple cores reduces the total time.

### I/O bound task

- A task is I/O bound when its speed is limited by waiting for input/output operations to complete. It spends most of its time waiting for external resources, such as disk reads, network requests, or database queries, so a faster CPU does not help much.

- I/O bound tasks benefit from concurrency, because while one thread waits for I/O, the CPU can run another thread.

> Most of web backend systems, are primarily I/O bound as they offload most of their jobs to external system. CPU bound tasks that they might do to are Image, Audio, Video processing is they might do but generally more optimized external services are used to do that.

## Underlying mechanisms for Threading

Most of modern language support multi-treading and concurrency regardless implementation of Go-Routines in GoLang, async-await in javascript and Virtual threads in Java all use the concept like thread and event-loop to support those features.

### Thread Model

- Thread is independent piece of work for operating system, it is a very small program of part of program that execute on CPU.

- when application / program run its added to stack as they execute and removed as the finish in a order, stack also maintains the memory for variable and OS also creates instruction pointer to point context for function to access them so only function in context can change or access them.

- OS controls thread scheduler which decide order, priority and pre-emptive time-slice for resources of execution for threads.

- Pre-emptive scheduling is stopping or pausing thread in middle of execution due blocking call like network request, time-slice expiration or interruption due to an higher priority thread like input form user

- Scheduler assigns different Thread labels to define its states
  1. New: when the tread is just create but not ready to be executed on CPU

  2. Ready : when the thread is ready to be executed on CPU`

  3. Block: when the thread was running but stopped / paused by OS scheduler

- Each thread belongs to it parent process and treads having same parent can share the memory like heap, global variable and dynamically added data with each other. Through this common memory thread can communicate with each other and share data without any extra serialization and deserialization process or copying the data with in memory. This can help to archive CPU parallelism.

<!-- .![threading model execution](image-5.png) convert this to text  -->

- Overhead of using thread
  1. memory exhaustion, as each tread requires some memory for maintaining stack, instruction pointer and creating to many threads or executing them in parallel can exhaust systems primary.

  2. creating thread, process of thread creation is system call to OS Kernel which setups different data structure, and instructs scheduler for thread priority and execution. All of these process takes 20-50ms which adds up as latency.

  3. context switch, when the scheduler pause and switch the tread running on the cpu, it has save the data, registers, and progress made, select next thread to be executed then create / load the data for next thread's data, registers, and progress made. This also take some time in 1-10 microseconds. This context switching is just the transition process and does does not benefits in terms of computation so its also adds up the latency per request and puts system in very bad position where high concurrency is expected.

### Event Loop Model

![Event Loop Model](./reference-images/event-loop-model.png)

- In the event loop model, all JavaScript code runs on a single thread, and the event loop ensures that this thread is never gets blocked while waiting for I/O.

- In the event loop, operations are executed asynchronously as they arrive.
  1. First, every async operation is accepted along with a callback.
  2. As soon as the CPU and resources are available, it starts running.
  3. If the operation is async, the callback is registered and the operation is handed off to libuv.
  4. After starting the operation, the event loop does not wait for the result. It moves on to the next task.
  5. When the result is ready, the callback is placed in a queue, and the event loop executes it once the call stack is empty.

- When two operations arrive at the exact same time, the event loop still handles them one at a time on the single thread. One is picked first, and the other waits in the queue until the first one finishes or registers its callback.

- When an operation is waiting for a result, libuv (the C library in Node.js that provides the event loop, async I/O, and the thread pool) hands it off to one of two places:
  - The OS, for network I/O, via `epoll` (Linux), `kqueue` (macOS), or `IOCP` (Windows). The OS tracks the result and notifies libuv when it is ready.
  - The thread pool, for file system operations, DNS lookups, and some crypto/zlib work. It has 4 threads by default, configurable with `UV_THREADPOOL_SIZE`.

  The event loop keeps processing other callbacks in the meantime, and when the result is ready, it runs the callback.

- The event loop runs in phases, and each phase has its own queue of callbacks:
  1. Timers: runs callbacks from `setTimeout` and `setInterval`.
  2. Pending callbacks: runs deferred system-level callbacks, such as some TCP errors.
  3. Poll: retrieves new I/O events and runs their callbacks. It blocks here only when there is nothing else to run.
  4. Check: runs `setImmediate` callbacks.
  5. Close callbacks: runs cleanup callbacks, such as `socket.on('close')`.

- Between phases, Node.js runs the micro-stask queues. `process.nextTick` callbacks run first, followed by Promise callbacks.

- I/O-bound work mostly waits, and the event loop offloads that waiting to the OS or thread pool, so one thread can serve many requests. CPU-bound work runs on the single JavaScript thread and blocks everything else, so every other request has to wait until it finishes. For CPU-bound work, use `worker_threads` or a separate process.

- In most SaaS backends, heavy tasks such as media processing and AI models are offloaded to other providers, so a Node backend mostly just makes requests and waits for the results.

- In the event loop model everything runs on the single thread without blocking the event loop.

- When a asynchronous just has to be executed then it takes an callback with it, it executes the call and never waits for it response, instead it handoff the control to next job, OS (`epoll` in linux and `Kqueue` in Mac) does the job for notifying when result is there, and then event loop resumes with execution of callback function provided. These can help in IO bound heavy system where most of the job are delegated to another systems

- Tread of for event loop model is, its does not block and wait for task. Languages like javascript provide mechanisms to give callbacks, promises and async and await to remove complications and add syntactic sugar over them for example `await` is JS keyword which internally does give-up the control and resume when the async call is responded.

![event model wokrking](./reference-images/event-model-working.png)
