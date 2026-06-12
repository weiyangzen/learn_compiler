# Research: sources/valgrind/coregrind/m_scheduler/ticket-lock-linux.c

## Purpose
This file implements the optional Linux fair scheduler lock. It uses a FIFO ticket-lock algorithm with futex waits and wakes so multiple runnable threads acquire the BigLock in ticket order on multicore systems.

## Important APIs and Data Structures
The concrete `struct sched_lock` contains volatile `head` and `tail` ticket counters, a small array of futex words, and an `owner` LWP id. `TL_FUTEX_COUNT_LOG2`, `TL_FUTEX_COUNT`, and `TL_FUTEX_MASK` define a 16-entry futex shard array used to avoid waking all waiters on every release.

Local functions implement the `sched_lock_ops` contract: name, create, destroy, get owner, acquire, and release. `ML_(linux_ticket_lock_ops)` exports the table.

## Control Flow
Creation allocates and zeroes the lock, asserts that each futex word is four bytes as required by Linux futexes, and emits optional Helgrind annotations. Acquisition atomically fetches and increments `tail` to obtain a ticket, chooses a futex shard from the ticket, and loops until `head` equals the ticket. If not ready, it waits with `futex(FUTEX_WAIT | FUTEX_PRIVATE_FLAG)` on the shard value, accepting `EAGAIN` as a race with wakeup and asserting on other futex errors. Once acquired, it marks the lock owner as `VG_(gettid)`.

Release asserts ownership, clears `owner`, atomically increments `head`, and checks whether `tail` indicates a waiter for the next ticket. If so, it increments the next ticket's futex shard and wakes waiters with `futex(FUTEX_WAKE | FUTEX_PRIVATE_FLAG)`.

## Dependencies
The file is Linux-specific and depends on futex syscall numbers and VKI futex constants, `VG_(do_syscall3)`, atomic `__sync_*` builtins, core allocation and libc helpers, process/thread id helpers, and optional Helgrind annotations.

## Integration Points
`sched-lock.c` exposes this implementation when `ENABLE_LINUX_TICKET_LOCK` is defined. `scheduler.c` requests it when fair scheduling is enabled or opportunistically allowed. Ownership checks feed `VG_(owns_BigLock_LL)` and scheduler sanity.

## Risks
The implementation depends on correct memory barriers around ticket counters and futex words. Futex misuse can deadlock the scheduler or wake too many/few waiters. Ticket counters are unsigned and can wrap; the algorithm expects wraparound behavior to remain coherent with equality checks and shard selection. The file comment notes performance can be worse than the generic lock when CPU frequency scaling is enabled.

## Test and Build Signals
Build signals require Linux futex headers/syscall constants and `ENABLE_LINUX_TICKET_LOCK`. Runtime signals include startup reporting `"ticket lock"`, fair acquisition order under contended threaded workloads, no futex assertion failures, correct owner tracking, and performance comparisons with `--fair-sched` enabled/disabled.
