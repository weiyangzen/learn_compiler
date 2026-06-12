# Research: sources/rust/src/tools/miri/src/concurrency/mod.rs

## Purpose
This file is the module root for Miri's concurrency subsystem. It declares the concurrency submodules and re-exports the core public types used elsewhere in Miri.

## Important APIs and Data Structures
- Public modules include `blocking_io`, `cpu_affinity`, `data_race`, `init_once`, `sync`, `thread`, and `weak_memory`.
- Private modules include `data_race_handler`, `vector_clock`, and the conditionally selected `genmc` module.
- Re-exports expose `AllocDataRaceHandler`, `GlobalDataRaceHandler`, `ExitType`, `GenmcConfig`, `GenmcCtx`, `GenmcEvalContextExt`, `run_genmc_mode`, and `VClock`.

## Control Flow
There is no runtime control flow beyond module selection. The `genmc` module path is conditionally redirected to `genmc/dummy.rs` unless the build has the `genmc` feature and targets Linux, 64-bit pointers, and little-endian.

## Dependencies
This module depends on the presence of the listed sibling modules and Rust conditional compilation. The GenMC selection depends on feature flags and target configuration.

## Integration Points
Other Miri modules import concurrency functionality through this root. The re-exports hide whether the real GenMC adapter or dummy module is compiled. `VClock` is kept private at its module path but exported here for users that need vector-clock state.

## Risks
The conditional GenMC selection means code can compile against the same names on unsupported platforms while executing dummy behavior, so tests must be explicit about platform and feature expectations. Adding new concurrency submodules or public types requires updating this root to make them visible. Re-export naming ties external call sites to the exact symbols exposed by either real or dummy GenMC implementations.

## Test and Build Signals
Build signals are mostly compile-time: normal Miri builds, GenMC-feature Linux builds, and unsupported-platform dummy builds should all compile. Module-level tests live in child modules such as `vector_clock`, `sync`, and `weak_memory`, not in this file.
