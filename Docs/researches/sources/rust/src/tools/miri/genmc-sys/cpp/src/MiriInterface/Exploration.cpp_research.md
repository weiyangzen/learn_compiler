# Research: sources/rust/src/tools/miri/genmc-sys/cpp/src/MiriInterface/Exploration.cpp

## Purpose
This C++ source implements the GenMC exploration/event side of `MiriGenmcShim`: scheduling, execution boundaries, memory operations, allocation, mutexes, thread lifecycle, blocking, and estimation-result extraction.

## Important APIs/Data Structures
Important methods include `schedule_next`, `handle_execution_start`, `handle_execution_end`, `handle_atomic_load`, `handle_non_atomic_load`, `handle_atomic_store`, `handle_non_atomic_store`, `handle_read_modify_write`, `handle_compare_exchange`, `handle_malloc`, `handle_free`, mutex handlers, and thread lifecycle handlers. Key GenMC types include `Action`, `Event`, `SAddr`, `ASize`, `SVal`, `MemOrdering`, `RMWBinOp`, `VerificationError`, `Invalid`, `Reset`, `Blocked`, `Finished`, and `Error`.

## Control Flow
Scheduling updates the current thread's next action kind, calls `GenMCDriver::scheduleNext`, and maps the variant to `SchedulingResult`. Execution start resets `threads_action_` with init-thread state. Each event handler calls the corresponding GenMC driver function at the current event, increments the per-thread event index by `ret.count`, then maps variants into Rust-facing result structs or errors. RMW and CAS split into read and write event handling. Mutex lock/try-lock/unlock model lock state as 0/1 and use GenMC lock/CAS APIs plus blocking annotations. Thread creation pushes a new action entry, while join/finish/kill forward lifecycle events.

## Dependencies
It depends on `MiriInterface.hpp`, CXX generated declarations, and many GenMC execution/support/verification headers. It also uses C++ standard utilities such as `std::visit`, `std::variant` helpers, `std::sqrt`, and smart pointers.

## Integration Points
Rust-side Miri calls these methods as it interprets program events in GenMC mode. The method results feed back into Rust memory, scheduling, mutex, and error handling. The build script compiles this file into the `genmc_interop` static library.

## Risks
Several paths have `FIXME(genmc)` notes for unhandled `Reset`, failure memory ordering, spurious CAS failures, and richer thread metadata. Unsupported return variants trigger `ERROR_ON`, which is suitable for catching contract drift but can abort new GenMC behavior. Event-index consistency in `threads_action_` is critical.

## Test/Build Signals
Compilation validates the bridge against GenMC headers. Runtime signals include correct explored/blocked execution counts, deterministic scheduling results, meaningful verification errors, and no `ERROR_ON` failures for supported event sequences.
