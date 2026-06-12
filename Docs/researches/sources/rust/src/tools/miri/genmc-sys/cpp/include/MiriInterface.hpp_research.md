# Research: sources/rust/src/tools/miri/genmc-sys/cpp/include/MiriInterface.hpp

## Purpose
This header declares the C++ shim that exposes GenMC driver functionality to Rust through CXX. It defines the event-handling surface Miri calls while interpreting concurrent executions.

## Important APIs/Data Structures
The central type is `MiriGenmcShim`, privately inheriting `GenMCDriver`. Important APIs include `create_handle`, `handle_execution_start/end`, memory load/store/RMW/CAS handlers, allocation/free handlers, thread lifecycle handlers, mutex handlers, `schedule_next`, result-query functions, and `get_estimation_results`. Helper namespaces convert `GenmcScalar`, `LoadResult`, `StoreResult`, `ReadModifyWriteResult`, `CompareExchangeResult`, `MutexLockResult`, and `MallocResult`.

## Control Flow
The header declares methods implemented in C++ sources and includes the generated `genmc-sys/src/lib.rs.h` after C++ types are declared. Inline helpers convert between Rust-shared FFI structs and GenMC `SVal`/result variants, constructing success/error/invalid/reset results.

## Dependencies
It depends on CXX generated headers, GenMC headers for execution labels, memory ordering, RMW operations, config, and driver APIs, plus `ResultHandling.hpp`.

## Integration Points
Rust's `cxx::bridge` definitions in `src/lib.rs` must match the forward-declared shared types and method signatures. Miri's Rust code calls these APIs when GenMC mode is enabled.

## Risks
The shim shares only simplified result structs instead of GenMC's rich types; unsupported GenMC return variants often trigger `ERROR_ON`. `set_log_level_raw` is explicitly not thread-safe due to GenMC global logging state. Include order is important for CXX-generated definitions.

## Test/Build Signals
Successful CXX bridge compilation validates signature compatibility. Runtime GenMC tests validate scheduling, event indexing, result conversion, and error propagation.
