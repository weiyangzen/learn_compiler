# Research: sources/valgrind/coregrind/m_scheduler/sema.c

## Purpose
This file implements the portable semaphore used by the generic scheduler lock. It is not a counting semaphore; it passes a single-byte token through a pipe to transfer ownership of the scheduler lock between OS threads.

## Important APIs and Data Structures
The public-in-module API implements `ML_(sema_init)`, `ML_(sema_deinit)`, `ML_(sema_down)`, and `ML_(sema_up)` for `vg_sema_t`. `vg_sema_t` stores read/write pipe file descriptors, `owner_lwpid`, and `held_as_LL`.

The static `sema_char` cycles from `A` to `Z` so pipe traffic is easier to interpret in `strace` or `truss`. Optional Helgrind inner-client annotations mark the semaphore as a write lock and mark the owner field as a benign race.

## Control Flow
`ML_(sema_init)` creates a pipe, converts both ends to safe file descriptors, initializes ownership to `-1`, creates the initial token by writing one byte, and emits lock-creation annotations. `ML_(sema_down)` asserts the current LWP does not already own the token, reads one byte from the pipe, retries on `EINTR`, validates the token byte, records `owner_lwpid`, and records the `as_LL` mode.

`ML_(sema_up)` asserts that the release mode matches the acquire mode, that the semaphore is initialized, and that the current LWP owns it. It clears ownership to zero, emits release annotations, and writes the next token byte to the pipe. `ML_(sema_deinit)` asserts initialization, emits destroy annotations, closes both descriptors, and resets fields.

## Dependencies
The implementation uses core pipe/read/write/close wrappers, safe fd handling, `VG_(gettid)`, debug logging, VKI errno constants, assertions, and optional `helgrind/helgrind.h` annotations through `ENABLE_INNER_CLIENT_REQUEST`.

## Integration Points
`sched-lock-generic.c` calls this module to implement scheduler-lock acquire/release. Scheduler sanity checks observe the generic lock owner through `sema.owner_lwpid`. Fork cleanup recreates the BigLock and therefore recreates the underlying pipe semaphore.

## Risks
Because the lock is represented by a pipe token, descriptor leaks, failed safe-fd conversion, or incorrect close behavior can break scheduling. `owner_lwpid` is used for assertions but is not independently synchronized beyond token ownership; annotation suppresses tool complaints. The deinit assertion expects the semaphore to have been initialized and not left at `owner_lwpid == -1`, so teardown ordering matters.

## Test and Build Signals
Runtime signals include successful pipe creation, blocking/unblocking behavior under threaded clients, retry on interrupted read, assertion on recursive acquisition, assertion on release by a non-owner, and no Helgrind false positives when inner annotations are enabled. Scheduler tests using the generic lock are the main integration coverage.
