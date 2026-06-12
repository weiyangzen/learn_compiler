# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/spinlock.h

Purpose: Defines a time-bounded cross-process spinlock used for sensitive Cygwin initialization paths. It serializes first-time initialization while avoiding permanent hangs if another process stalls.

Important APIs/data structures: `SPINLOCK_WAIT` is the default 15-second timeout in 100 ns units. `spinlock` stores a pointer to the shared lock word, the observed original value, and the value to set on destruction. It uses `InterlockedExchange` and `NtQuerySystemTime`.

Control flow: Construction checks whether the shared word already has the desired value. If the word is zero, it exchanges in `-1` and becomes initializer. If another process is initializing, it repeatedly exchanges/waits/yields until the value changes or timeout expires. Destruction writes the desired final value. `multiple_cygwin_problem` restores the previous value before reporting a version/problem condition.

Dependencies: Includes `ntdll.h`; relies on `LONG`, `LARGE_INTEGER`, `InterlockedExchange`, `NtQuerySystemTime`, `yield`, and `multiple_cygwin_problem`.

Integration points: Shared initialization code can create a `spinlock` around one-time setup of shared memory or global state before normal synchronization is available.

Risks: Timeout fallback means two initializers can proceed after a stalled process; callers must tolerate or detect that. The class has a FIXME noting it is not generally cleaned up through a global list. Misusing the final `setto` value can mark partially initialized data as ready.

Test/build signals: Build should resolve NT time and atomic APIs. Runtime tests should cover first initializer, concurrent waiters, already-initialized fast path, timeout behavior, and cleanup on problem reporting.
