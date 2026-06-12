# Research: sources/rust/src/tools/miri/src/concurrency/thread.rs

## Purpose
This file implements Miri's thread model, scheduling loop, blocking and unblocking callbacks, thread-local allocation handling, thread creation, joining, detaching, termination, and the main interpreter loop for multithreaded execution.

## Important APIs and Data Structures
- `ThreadId` is an indexed thread identifier with `MAIN_THREAD`.
- `BlockReason` enumerates all scheduler-visible blocking causes, including join, sleep, sync primitives, host I/O, and GenMC.
- `UnblockKind` distinguishes normal readiness from timeout.
- `ThreadState` tracks enabled, blocked, and terminated threads.
- `ThreadJoinStatus` tracks joinable, detached, and joined lifecycle states.
- `Thread` stores state, name, stack, origin span, stack-empty callback, user-relevant frame cache, unwind payloads, and last OS error location.
- `ThreadManager` owns all threads, active-thread state, TLS allocation mapping, scheduling flags, and fixed/random scheduling policy.
- Public `EvalContextExt` exposes thread creation, TLS allocation, block/unblock, join/detach, active stack accessors, preemption, and `run_threads`.

## Control Flow
The scheduler runs the active enabled thread until it blocks, terminates, or yields. In GenMC mode, scheduling is delegated to GenMC and Miri implicitly unblocks `BlockReason::Genmc` threads when GenMC schedules them. Outside GenMC, Miri polls host I/O when allowed, fires expired deadlines, then selects an enabled thread by fixed round-robin or random choice. If all threads are blocked, it either sleeps for the next timeout, waits for host I/O, or reports a global deadlock.

Thread creation allocates a new `Thread`, informs the active data-race backend, optionally writes the new thread ID to user memory, switches to the new thread to push the root frame, and restores the old active thread. Termination marks the active thread terminated, deallocates or leaks TLS according to `TlsAllocAction`, notifies the data-race backend, and unblocks joiners. Join marks the target as joined, blocks if it is still running, and establishes backend synchronization when the join completes. The main run loop repeatedly schedules, executes one interpreter step, invokes stack-empty callbacks, and terminates threads when callbacks finish.

## Dependencies
The file depends on rustc frame, ABI, span, target, and indexing APIs; Miri machine state; data-race backends; GenMC hooks; TLS destructors; blocking I/O and epoll shims; random scheduling; Ctrl-C status; and interpreter stack/frame types. It also interacts with allocation APIs for thread-local statics.

## Integration Points
This is a central integration point for the evaluator (`run_threads`), platform thread shims, TLS shims, data-race detection, GenMC exploration, diagnostics, and blocking I/O. Synchronization primitives in `sync.rs` and `init_once.rs` use `block_thread` and `unblock_thread` to suspend and resume threads. Diagnostics use blocked stacks and thread display names for deadlock and error reporting.

## Risks
Scheduler behavior is intentionally nondeterministic unless fixed scheduling is configured, so tests must control seeds or use robust assertions. Callback execution switches active threads temporarily, which makes borrow discipline and restoration critical. GenMC mode bypasses ordinary scheduling assumptions and disallows timeouts. Thread lifecycle state uses assertions for internal invariants, while user-facing UB is thrown for invalid detach/join operations. TLS cleanup can either deallocate or leak as static roots, so leak checks depend on correct termination paths.

## Test and Build Signals
Useful tests include thread create/start, join, exclusive join, detach, TLS initialization and cleanup, timeouts, host I/O blocking, deadlock reporting, fixed and randomized scheduling, preemption, main-thread shutdown yielding, and GenMC thread creation/scheduling/finish hooks. Existing unit-style coverage is limited here; integration tests through Miri's thread shims are the primary signal.
