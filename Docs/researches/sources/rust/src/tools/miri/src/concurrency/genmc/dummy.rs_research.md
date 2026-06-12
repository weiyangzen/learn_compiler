# Research: sources/rust/src/tools/miri/src/concurrency/genmc/dummy.rs

## Purpose
This file provides placeholder GenMC definitions for builds or targets where the real GenMC backend is unavailable. It keeps the rest of Miri type-checkable while making actual GenMC execution unreachable or explicitly unsupported.

## Important APIs/data structures
It defines dummy `ExitType`, empty `GenmcCtx`, and empty `GenmcConfig`, plus stubbed `run_genmc_mode` and `GenmcEvalContextExt`. Methods on `GenmcCtx` mirror the real backend interface for scheduling, memory events, allocation, thread events, exit handling, and provenance visiting.

## Control flow
All operational methods panic with `unreachable!()` because they should never run when the real GenMC backend is disabled. `GenmcConfig::parse_arg` returns an error explaining that GenMC is disabled in this build or unsupported on the target. `validate` is a no-op so non-GenMC configurations can proceed.

## Dependencies
The file imports the same public types that real GenMC signatures require: atomic ordering enums, allocation identifiers, memory kinds, scalar values, thread management, interpreter context types, and provenance visitor traits.

## Integration points
Conditional compilation can swap this module in place of the real GenMC implementation while keeping call sites unchanged. CLI parsing still produces a clear error if users request GenMC on an unsupported build.

## Risks
Any accidental construction or use of dummy GenMC runtime paths will panic. The dummy interface must stay in sync with the real GenMC interface; signature drift would break conditional builds or hide missing implementations.

## Test/build signals
The primary signal is successful compilation on non-GenMC targets and a user-facing error for `-Zmiri-genmc`. GenMC-disabled CI should ensure no real runtime path reaches the `unreachable!()` methods.
