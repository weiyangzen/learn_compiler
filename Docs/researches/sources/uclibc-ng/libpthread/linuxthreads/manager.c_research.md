# Research: sources/uclibc-ng/libpthread/linuxthreads/manager.c

## Purpose
Implements the LinuxThreads manager thread responsible for thread creation, reaping clone children, resource reclamation, debug events, semaphore posts from signal handlers, and process-wide exit coordination.

## Important APIs/Data Structures
Defines `__pthread_handles`, `__pthread_handles_num`, `__pthread_threads_debug`, `__pthread_threads_events`, `and __pthread_last_event. Key routines include __pthread_manager`, `__pthread_manager_event`, `pthread_handle_create`, `pthread_allocate_stack`, `pthread_free`, `pthread_exited`, `pthread_reap_children`, `and __pthread_manager_sighandler`.

## Control Flow
The manager blocks most signals, then loops on `poll or select over the request pipe. It handles REQ_CREATE by allocating a stack/descriptor and calling clone`, `REQ_FREE by freeing joined/detached resources`, `REQ_PROCESS_EXIT by canceling and waiting for peers`, `REQ_MAIN_THREAD_EXIT by waking the main thread after all others exit`, `REQ_POST by delegating sem_post`, `and debug/kick requests. Child death is detected through the cancel signal handler and reaped with waitpid(...`, `__WCLONE)`.

## Dependencies
Depends on `pthread.h`, `internals.h`, `spinlock.h`, `restart.h`, `semaphore.h`, `clone/__clone2`, `mmap`, `waitpid`, scheduler APIs, and MMU/NOMMU configuration.

## Integration Points
`pthread.c` starts the manager and sends creation requests. `join.c` and detach send `REQ_FREE`. `semaphore.c` sends `REQ_POST` from signal handlers. Debugger event hooks consume create/reap notifications.

## Risks
Stack address reservation, handle validity, and live-list mutations are high risk. The code has separate MMU, NOMMU, TLS, ia64, and debug-event paths. Incorrect wakeups or failed cleanup can leak stacks, leave zombies, or delay process shutdown.

## Test/Build Signals
Cover thread creation with default/user stacks, detached threads, join reclamation, main-thread `pthread_exit`, process `exit`, signal death propagation, semaphore post in signal handler, and builds across MMU/NOMMU and ia64/non-ia64 clone paths.
