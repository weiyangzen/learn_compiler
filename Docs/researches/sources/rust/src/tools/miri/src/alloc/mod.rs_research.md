# Research: sources/rust/src/tools/miri/src/alloc/mod.rs

## Purpose

This module wires together Miri's allocation-byte storage and conditional isolated allocator implementation. It provides a stable module surface so the rest of Miri can refer to `isolated_alloc` regardless of feature/platform support.

## Important APIs/Data Structures

- `mod alloc_bytes` contains `MiriAllocBytes` and `MiriAllocParams`.
- `pub mod isolated_alloc` is the real Unix/native-lib allocator when `all(feature = "native-lib", unix)`.
- The fallback `isolated_alloc::IsolatedAlloc(!)` is an uninhabited stub with unreachable methods.
- `pub use self::alloc_bytes::{MiriAllocBytes, MiriAllocParams}` exposes storage types.

## Control Flow

Compilation selects either the real isolated allocator or the stub via cfg attributes. Runtime code that reaches the stub's methods is unreachable by construction because native-lib mode should not be active on unsupported builds.

## Dependencies

The real branch depends on `isolated_alloc.rs`; the stub only depends on `std::alloc::Layout`. `alloc_bytes.rs` is always compiled.

## Integration Points

Other modules import `crate::alloc::{MiriAllocBytes, MiriAllocParams}` and `crate::alloc::isolated_alloc::IsolatedAlloc` without scattering cfgs. Native-lib setup and allocation-address logic depend on that abstraction.

## Risks

The stub is deliberately nonfunctional; any cfg mistake that allows native-lib code to call it will panic or hit impossible matches. Adding methods to the real allocator requires keeping the stub signature-compatible.

## Test/Build Signals

Signals are successful builds both with and without Unix native-lib support. `./miri check` covers the stub on unsupported configs, while native-lib feature builds cover the real allocator.
