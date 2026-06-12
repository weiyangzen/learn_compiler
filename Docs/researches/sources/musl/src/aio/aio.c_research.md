# Research: sources/musl/src/aio/aio.c

## Purpose
This source contains musl's thread-backed asynchronous I/O engine. It maps file descriptors to per-fd queues, starts worker threads for `aio_read`/`aio_write`, handles cancellation/close interactions, and delivers completion through `aiocb` state, futex wakeups, signals, or `SIGEV_THREAD` callbacks.

## Important APIs/Data Structures
- Implemented function definitions: `__aio_get_queue`, `__aio_unref_queue`, `cleanup`, `io_thread_func`, `submit`, `aio_read`, `aio_write`, `aio_fsync`, `aio_return`, `aio_error`, `aio_cancel`, `__aio_close`, `__aio_atfork`.
- Important structures/types referenced: `aio_thread`, `aiocb`, `aio_queue`, `aio_args`, `sigevent`.
- Important helper calls include: `op`, `running`, `err`, `MAX`, `fcntl`, `__getauxval`, `calloc`, `a_swap`, `__wake`, `getpid`, `getuid`, `__pthread_self`, `sigev_notify_function`, `lseek`, `write`, `pwrite`, `read`, `pread`, `fsync`, `fdatasync`, `pthread_create`, `sem_wait`, `a_cas`, `pthread_rwlock_tryrdlock`.

## Control Flow
The main flow obtains or creates an `aio_queue` under the global fd map lock, allocates an `aio_thread`/argument bundle, links the operation into the queue, starts a blocked-signal worker thread, performs `pread`/`pwrite` or append/seek handling, then runs cleanup to publish return/error values and notify waiters. Cancellation and close paths walk the queue, mark running workers, and wait for cleanup when required.

## Dependencies
- Direct includes: `<aio.h>`, `<pthread.h>`, `<semaphore.h>`, `<limits.h>`, `<errno.h>`, `<unistd.h>`, `<stdlib.h>`, `<sys/auxv.h>`, `"syscall.h"`, `"atomic.h"`, `"pthread_impl.h"`, `"aio_impl.h"`.
- Depends on musl internal synchronization and syscall helpers such as `atomic.h`, `pthread_impl.h`, `aio_impl.h`, futex wake/wait helpers, and libc allocation aliases where present.
- Depends on POSIX AIO public data (`struct aiocb`, `struct sigevent`) and pthread primitives for worker execution and queue synchronization.

## Integration Points
- Integrates with public `<aio.h>` APIs and internal libc hooks used by `close`/cancellation paths to keep async operations coherent with file descriptor lifetime.
- Completion state is published in `aiocb` fields consumed by `aio_error`, `aio_return`, `aio_suspend`, `aio_cancel`, and `lio_listio` batch logic.
- Signal and thread notifications integrate with the process signal subsystem and pthread cancellation state.

## Risks
- AIO behavior is concurrency-heavy: missed wakeups, incorrect queue reference counts, or signal-mask mistakes can deadlock close/cancel/suspend paths or leak worker state.
- Async-signal-safety constraints are strict because close can invoke AIO cancellation; changing lock order or replacing futex wakeups with pthread waits can break that contract.
- File offset, append, and seekable/non-seekable handling must stay consistent with POSIX semantics and kernel fd behavior.

## Test/Build Signals
- Build signal: compile with pthread, signal, syscall, and AIO internals available; missing internal headers or allocation aliases indicate integration breakage.
- Runtime signal: tests should cover read/write completion, cancellation, `aio_suspend` timeout/interruption, `lio_listio` wait/nowait modes, signal notifications, and close while operations are outstanding.
- Stress signal: multi-fd and repeated open/close workloads should show no deadlocks, leaked queues, or stuck `EINPROGRESS` states.
