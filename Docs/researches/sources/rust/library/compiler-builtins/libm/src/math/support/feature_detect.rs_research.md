# Research: sources/rust/library/compiler-builtins/libm/src/math/support/feature_detect.rs

## Purpose
This file provides shared runtime target-feature detection utilities for `libm` architecture-specific implementations. It supplies bit-mask generation, one-time function selection, and atomic flag caching.

## Important APIs/Data Structures
`unique_masks!` creates sequential one-bit constants and test-only `ALL`/`NAMES` arrays. `select_once!` stores a selected function pointer in an `AtomicPtr`. `Flags(u32)` is a small bitflag wrapper. `get_or_init_flags_cache` stores detected feature flags in an `AtomicU32`, reserving the top bit for initialization.

## Control Flow
`get_or_init_flags_cache` loads cached bits with relaxed ordering, calls `cold_path()` and `init` if the initialized bit is absent, inserts the initialized marker, and stores the result. `select_once!` begins with an initializer function pointer; the first call selects and stores the real implementation, then forwards the call.

## Dependencies
It requires `core::sync::atomic`. A compile-time guard asserts pointer atomics imply `AtomicU32` support. It calls `crate::support::cold_path` to keep initialization off the hot path.

## Integration Points
Architecture modules can use these helpers behind `#[cfg(target_has_atomic = "ptr")]` via `support/mod.rs`. They are a local substitute for ifunc/linker dispatch.

## Risks
Relaxed atomics are correct only if detection is deterministic. `init` may run more than once under races. The top bit cannot be assigned to a feature mask.

## Test/Build Signals
Unit tests verify mask generation, flag-cache reuse, and one-time function selection behavior.
