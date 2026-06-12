# Research: sources/valgrind/coregrind/m_scheduler/priv_sema.h

## Purpose
This private header declares Valgrind's scheduler semaphore abstraction. The implementation is described as a pipe-based token-passing scheme rather than a conventional counting semaphore, and it is used by the generic scheduler lock.

## Important APIs and Data Structures
`vg_sema_t` contains two pipe file descriptors, `owner_lwpid`, and `held_as_LL`. `owner_lwpid` records the LWP that currently owns the token. `held_as_LL` records whether the semaphore was acquired through a low-level lock path, allowing matching acquire/release assertions.

The declared functions are `ML_(sema_init)`, `ML_(sema_deinit)`, `ML_(sema_down)`, and `ML_(sema_up)`.

## Control Flow
Callers initialize the semaphore, acquire a token with `sema_down`, release it with `sema_up`, and eventually deinitialize it. The `as_LL` argument must match between down and up for a held token.

## Dependencies
The header includes `pub_core_basics.h` for `Bool` and core integer types. The implementation relies on core file, process, assertion, and optional inner-client-request helpers.

## Integration Points
`sched-lock-generic.c` embeds `vg_sema_t` inside its concrete `struct sched_lock`. `sema.c` implements the declared operations using pipes and owner tracking. The BigLock reaches this path when the generic scheduler lock implementation is selected.

## Risks
The abstraction is OS-portability-sensitive because it assumes pipe semantics are sufficient for blocking token transfer. Ownership state is used for assertions and scheduler sanity, so stale or incorrect `owner_lwpid` values can create false panics or mask real lock ownership bugs.

## Test and Build Signals
Compile-time signals are successful inclusion by generic lock code. Runtime signals include pipe creation through `VG_(pipe)`, safe fd handling, correct acquire/release under scheduler load, assertion failure on recursive acquisition, and clean close during deinitialization.
