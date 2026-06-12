# Research: sources/newlib-cygwin/winsup/cygwin/aio.cc

## Purpose

`aio.cc` implements Cygwin's POSIX asynchronous I/O API. It supports an inline path for local binary files that can use Windows asynchronous `pread`/`pwrite`, and a queued path serviced by internal `cygthread` worker threads for sockets, pipes, text-mode files, locked files, or descriptors where positioned I/O is unavailable.

## Important APIs/Data Structures

- Public APIs: `aio_read`, `aio_write`, `aio_cancel`, `aio_error`, `aio_fsync`, `aio_return`, `aio_suspend`, and `lio_listio`.
- Initialization state: `aioinitialized` is an interlocked tri-state flag: `0` uninitialized, positive initializing, negative initialized.
- Inline execution state: `evt_handles[AIO_MAX]`, `evt_aiocbs[AIO_MAX]`, per-slot `evt_locks`, and global `slotcrit`.
- Queued execution state: `worksem`, `workcrit`, and `TAILQ_HEAD(queue, aiocb) worklist`.
- Helpers: `aiochkslot`, `aiogetslot`, `aiorelslot`, `asyncread`, `asyncwrite`, `aiowaiter`, `aioworker`, `aioqueue`, `aionotify`, and `aionotify_on_pthread`.
- List I/O completion state uses `struct __liocb`, specifically `lio_count` and `lio_sigevent` attached through `aiocb::aio_liocb`.

## Control Flow

`aioinit` lazily initializes the subsystem once. It creates worker threads, event handles, critical sections, the work semaphore, and one waiter thread. Concurrent callers spin/yield until the initializing thread flips `aioinitialized` negative.

`aio_read` and `aio_write` validate the `aiocb`, initialize AIO, reject reuse if the operation is already in progress or already assigned to a slot, set `aio_lio_opcode`, `aio_errno`, and `aio_rbytes`, normalize zeroed signal events to `SIGEV_NONE`, then call `asyncread` or `asyncwrite`. These helpers reserve a slot, set `aio_wincb.event`, mark `EBUSY`, and call the descriptor's `pread` or `pwrite`. If no slot is available or the descriptor reports `ESPIPE`, the request is queued for workers.

`aioworker` waits on `worksem`, removes a queued request only when a slot is available, and dispatches `LIO_NOP`, `LIO_READ`, or `LIO_WRITE`. If an operation could not use positioned I/O because of `ESPIPE`, the worker simulates it synchronously by seeking, reading or writing, restoring the original position, and either signaling the event or releasing the slot itself. Completed queued work triggers `aionotify`.

`aiowaiter` waits for any inline event with `WaitForMultipleObjects`. It synchronizes with the slot lock to avoid observing completion before setup is finished, translates NT completion status into `aio_errno` and `aio_rbytes`, calls notification logic, frees the slot, and posts `worksem` so queued requests can advance.

`aio_cancel` removes matching requests still on `worklist`, marks them `ECANCELED`, and delivers per-request notification. In-flight operations are not cancelled; the implementation therefore returns either `AIO_CANCELED` or `AIO_ALLDONE`.

`aio_suspend` delegates to `aiosuspend`, which scans a list, builds a signal mask for outstanding operations, waits with `sigtimedwait`, and updates relative timeout accounting with `CLOCK_MONOTONIC`.

`lio_listio` validates the mode and request count, optionally allocates a shared `__liocb` for `LIO_NOWAIT` group notification, submits each requested read/write through the ordinary APIs, and for `LIO_WAIT` loops through `aiosuspend` until all active entries finish.

## Dependencies

- Cygwin descriptor and path infrastructure: `cygheap_fdget`, `fhandler` methods, `dtable`, and `cygheap`.
- Threading and synchronization: `cygthread`, `CRITICAL_SECTION`, Windows events, `WaitForMultipleObjects`, `sem_t`, and interlocked operations.
- Signal/pthread integration: `sig_send`, `sigtimedwait`, `pthread_create`, `pthread_testcancel`, detached pthread attributes, and `SIGEV_*`.
- Time support: `get_clock(CLOCK_MONOTONIC)` and `valid_timespec`.
- Error conversion: `get_errno`, `set_errno`, `geterrno_from_nt_status`, and NT status macros.

## Integration Points

- Exposes the POSIX AIO ABI expected by libc callers while using Cygwin `fhandler` methods for actual file/socket/pipe behavior.
- Uses internal Cygwin threads rather than application threads for queued work.
- Integrates with Cygwin signal delivery for `SIGEV_SIGNAL` and creates detached pthreads for `SIGEV_THREAD`.
- Shares `aio_liocb` state across operations launched by `lio_listio` so the final request can emit group completion notification.
- Uses `aio_errno` states as an internal protocol: `EINPROGRESS` for queued, `EBUSY` for physical asynchronous I/O, `ENOBUFS` for slot pressure, and final errno values for completion.

## Risks

- The implementation depends on callers not reusing or freeing `aiocb` storage while an operation is in progress.
- Cancellation only covers requests still queued; in-flight inline or worker-dispatched operations are reported as already done rather than not cancelled.
- Worker fallback for non-positioned descriptors temporarily seeks the shared descriptor and can race with other file-position users.
- `WaitForMultipleObjects` limits inline operations to `AIO_MAX`; slot starvation is handled by queueing, but queue progress relies on waiter semaphore posts.
- `lio_listio` counts submitted operations optimistically and does not propagate individual submission failures beyond per-`aiocb` status.
- `SIGEV_THREAD` spawns detached pthreads and assumes user callbacks will not block cleanup paths.

## Test/Build Signals

- Build requires Cygwin definitions for `struct aiocb`, `struct __liocb`, `AIO_MAX`, `AIO_LISTIO_MAX`, and `TAILQ_*`.
- Useful runtime signals include debug prints for slot acquisition/release, waiter completions, worker queueing, and `SIGEV_THREAD` creation failures.
- Tests should cover inline file read/write, queued fallback on pipe/socket or non-seekable descriptors, slot exhaustion, `aio_return` single-use semantics, `aio_cancel` on queued requests, `aio_suspend` timeout behavior, and `lio_listio` group notification.
- Error-path tests should verify `EINVAL`, `EAGAIN`, `EINPROGRESS`, `ECANCELED`, `EBADF`, and simulated `ESPIPE` behavior.
