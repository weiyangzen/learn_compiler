# Research: sources/rust/src/tools/miri/src/concurrency/genmc/mod.rs

## Purpose
This file is the main Rust interface to the GenMC model checker. It owns the C++ driver handle, per-execution state, shared global allocation state, and event methods that tell GenMC about memory, allocation, thread, and exit actions.

## Important APIs/data structures
`ExecutionEndResult` reports whether GenMC found an error, needs another execution, or is done. `ExitType` and private `ExitStatus` track program termination semantics. `PerExecutionState` stores thread-ID mapping, the data-race suppression flag, remembered exit status, and shared-allocation provenance map. `GlobalState` stores the global allocation handler. `GenmcCtx` owns a `UniquePtr<MiriGenmcShim>` plus per-execution and global state.

## Control flow
`GenmcCtx::new` creates a driver handle from parsed config. `prepare_next_execution` resets Rust-side per-execution state and starts a GenMC execution. `handle_execution_end` asks GenMC to finish the execution, checks delayed errors, and decides whether exploration is done. Memory methods convert values, call GenMC's load/store/RMW/CAS/non-atomic handlers, skip invalid executions with `GenmcSkip`, and return values or coherence decisions back to Miri. Allocation and deallocation methods delegate address choice to GenMC except for globals. Thread methods inform GenMC about create, join, finish, kill, and remembered exit status.

## Dependencies
The module depends on `genmc_sys` for the driver shim and GenMC scalar/order types, helper conversion routines, global allocation handling, thread-id mapping, GenMC config, run loop, shims, diagnostics, interpreter memory/thread APIs, and Miri atomic operation definitions.

## Integration points
`GlobalDataRaceHandler::Genmc` stores an `Rc<GenmcCtx>`, and atomic/data-race paths delegate to this module when GenMC mode is active. The run loop repeatedly creates executions around `GenmcCtx`, while scheduling and shim modules use the context to coordinate with GenMC.

## Risks
GenMC mode disables borrow tracking and has strict support limits: 64-bit little-endian targets, no wildcard provenance, atomic access size limits, and incomplete compare-exchange failure-order support. The `allow_data_races` flag must not nest and must prevent forwarding internal validation accesses. Miri memory is only updated for stores that GenMC says are coherence-order maximal, so stale or incorrect decisions desynchronize the two models.

## Test/build signals
Strong signals are GenMC-enabled integration tests covering atomic loads/stores/RMW/CAS, non-atomic race reports, allocation/deallocation, global address consistency, thread lifecycle, and exit behavior across repeated executions. Non-GenMC builds rely on the dummy module instead.
