# Research: sources/newlib-cygwin/winsup/cygserver/threaded_queue.cc

## Purpose
`threaded_queue.cc` implements a simple Win32-thread-backed work queue used by cygserver for request processing and process cleanup. It also implements submission-loop threads that feed work into queues.

## Important APIs/Data Structures
The file implements `queue_request`, `threaded_queue`, and `queue_submission_loop`. `threaded_queue` stores worker counts, busy count, running state, submitter list, request linked list, critical section, and a request-count semaphore. `queue_submission_loop` stores running state, optional interrupt event, queue pointer, thread handle, thread ID, and list linkage.

## Control Flow
Queue construction initializes a critical section, creates a semaphore whose count mirrors pending requests, and starts initial workers. `add_submission_loop` links a submitter atomically and starts it if the queue is running. `start` marks the queue running and starts all submission loops. `add` appends a request, releases the semaphore, and creates an extra worker if all workers are busy. Worker threads wait on the semaphore, pop requests under lock, run `process`, and delete the request. `stop` stops submitters, wakes workers with semaphore releases, and waits until worker count drops to zero.

## Dependencies
The implementation depends on `woutsup.h`, Win32 threads/events/semaphores/critical sections, interlocked helpers from `threaded_queue.h`, and logging helpers.

## Integration Points
`cygserver.cc` uses one queue for accepted client requests. `process_cache` embeds a queue and an interruptible submission loop for process-exit cleanup. `process_cleanup` and `server_request` derive from `queue_request`.

## Risks
Non-interruptible submission loops are stopped with `TerminateThread`, which can bypass normal cleanup. `add` appends by linear scan, which is acceptable for modest queue depths but can become expensive under backlog. Worker creation is unbounded beyond the initial count except by system resources.

## Test/Build Signals
Signals include concurrent request handling, queue shutdown, interruptible process-cache loop shutdown, and heavy request bursts that force dynamic worker creation.
