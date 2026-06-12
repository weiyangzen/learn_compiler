# Research: sources/rust/src/tools/miri/src/concurrency/genmc/scheduling.rs

## Purpose
This file lets GenMC control thread scheduling at points that can affect the concurrent execution. It classifies the next Miri instruction as atomic-load-like, atomic-non-load-like, or non-atomic and asks GenMC for the next runnable thread when needed.

## Important APIs/data structures
`NextInstrKind` is internal and distinguishes `MaybeAtomic(ActionKind)` from `NonAtomic`. `get_next_instruction_kind` inspects the active thread's current MIR location. `get_function_kind` classifies calls, intrinsics, foreign functions, and intercepted synchronization functions. `GenmcCtx::schedule_thread` is the runtime scheduling entry point.

## Control flow
If the active thread is blocked, classification conservatively returns load-like. If execution is on a MIR statement or non-call terminator, it returns non-atomic and Miri keeps running the current thread. For call terminators, atomic intrinsics and selected intercepted sync functions are classified for GenMC's writes-first scheduling. `schedule_thread` passes the active GenMC thread ID and action kind to the driver, then either schedules the returned Miri thread, stops a blocked/finished execution, or panics on delayed GenMC errors.

## Dependencies
The module depends on GenMC `ActionKind` and `ExecutionStatus`, Miri MIR frame inspection, thread ID mapping in `GenmcCtx`, diagnostic symbols for mutex lock/try_lock/unlock, and `throw_machine_stop` termination paths.

## Integration points
The Miri scheduler calls this method in GenMC mode to choose when and where to switch threads. The classification must stay synchronized with functions intercepted by GenMC shims; otherwise GenMC may miss a scheduling-relevant synchronization point.

## Risks
Unknown function calls are conservatively considered load-like if they could be foreign or opaque, which is safe but may increase exploration work. Missing an intercepted atomic/synchronization function in `get_function_kind` can make the scheduler skip a necessary GenMC decision. Blocked and finished statuses terminate the current execution without normal leak checking in blocked cases.

## Test/build signals
Tests should cover classification of atomic intrinsics, regular calls, foreign calls, mutex diagnostic items, blocked threads, and GenMC statuses `Ok`, `Blocked`, `Finished`, and `Error`. Integration coverage should demonstrate that GenMC explores alternative schedules around atomic and synchronization calls.
