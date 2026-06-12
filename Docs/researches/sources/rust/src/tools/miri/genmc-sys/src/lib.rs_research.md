# Research: sources/rust/src/tools/miri/genmc-sys/src/lib.rs

## Purpose

This Rust module is the public cxx bridge between Miri and the C++ GenMC shim. It defines Rust-visible bridge types, re-exports `UniquePtr`, provides one safe constructor for `MiriGenmcShim`, and gives parsing/default behavior for GenMC parameters and logging.

## Important APIs/Data Structures

- `create_genmc_driver_handle(&GenmcParams, LogLevel, bool) -> UniquePtr<MiriGenmcShim>` is the safe entry point for constructing the C++ driver.
- `GENMC_LOG_LEVEL: OnceLock<LogLevel>` ensures GenMC's unsafe global log level is set at most once.
- `GenmcParams` carries estimation limit, random seed printing, symmetry reduction, graph printing, and weak-memory-emulation disablement across the ABI.
- `LogLevel`, `ExecutiongraphPrinting`, `SchedulePolicy`, `MemOrdering`, `RMWBinOp`, `AssumeType`, and result structs mirror C++/GenMC concepts for cxx.
- `GenmcScalar` represents an optional initialized scalar with raw value plus pointer provenance base address.

## Control Flow

The constructor initializes GenMC logging through `set_log_level_raw` only during the first call, asserts subsequent calls use the same level, then calls unsafe C++ `MiriGenmcShim::create_handle`. Bridge method declarations expose execution start/end, atomic and non-atomic memory operations, allocation/free, thread lifecycle, assumptions, mutexes, and scheduling to safe Rust methods on a pinned shim.

## Dependencies

The module depends on the `cxx` crate, `std::sync::OnceLock`, and C++ declarations in `MiriInterface.hpp`. It must stay ABI-compatible with copied GenMC enum discriminants and with the cxx-generated C++ header consumed by `Setup.cpp`.

## Integration Points

Miri's GenMC implementation imports this crate to create a model-checker handle and report interpreter events. The C++ side includes the generated bridge header. CLI parsing uses `FromStr` for log level and scheduling policy strings.

## Risks

Enum layout drift between GenMC/C++ and the Rust bridge would break event semantics. The `GenmcParams` field order matters because cxx emits a repr-compatible shared struct. `GenmcScalar` uses `is_init` instead of `Option`, so callers must respect the invalid/uninitialized conventions. Changing log level after handle creation intentionally panics to prevent data races.

## Test/Build Signals

Build signals include cxx bridge compilation, C++ static assertions emitted by cxx for shared enums, and `./miri check/build --features genmc`. Runtime coverage should include atomic load/store/RMW/compare-exchange paths, allocation/free, thread scheduling, and log-level parsing.
