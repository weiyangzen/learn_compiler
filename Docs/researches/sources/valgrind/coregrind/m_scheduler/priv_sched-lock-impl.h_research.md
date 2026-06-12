# Research: sources/valgrind/coregrind/m_scheduler/priv_sched-lock-impl.h

## Purpose
This private header defines the scheduler lock implementation vtable used by the scheduler lock dispatcher. It separates the public internal lock API from the concrete implementations, allowing the generic pipe-backed lock and optional Linux ticket lock to share one call surface.

## Important APIs and Data Structures
`struct sched_lock_ops` contains function pointers for naming, creating, destroying, querying ownership, acquiring, and releasing a scheduler lock. The opaque `struct sched_lock` is defined by each implementation file. The header declares `ML_(generic_sched_lock_ops)` and `ML_(linux_ticket_lock_ops)` as implementation tables.

## Control Flow
There is no executable control flow in this header. It establishes the contract consumed by `sched-lock.c`: the dispatcher stores a pointer to one `sched_lock_ops` table and forwards all scheduler-lock operations through it.

## Dependencies
The header only includes `pub_core_basics.h` for `HChar`. It relies on `struct sched_lock` being forward-declared by `priv_sched-lock.h` or otherwise visible to function pointer declarations.

## Integration Points
`sched-lock.c` imports this header to select and dispatch lock implementations. `sched-lock-generic.c` and `ticket-lock-linux.c` each define a concrete `struct sched_lock` and publish a matching `sched_lock_ops` table. `scheduler.c` reaches these implementations indirectly through `priv_sched-lock.h`.

## Risks
The contract is not type-rich: ownership is reported as an `int`, and all implementation state is hidden behind an opaque pointer. Any implementation that violates ownership semantics, blocking semantics, or allocation lifetime can break the BigLock and therefore all thread scheduling. Adding a new operation requires coordinated edits across the dispatcher and all implementations.

## Test and Build Signals
Compile-time success requires all declared ops tables to be provided when the corresponding build option enables them. Runtime signals include correct scheduler initialization, BigLock acquire/release behavior, and `VG_(owns_BigLock_LL)` ownership checks under both generic and ticket lock configurations.
