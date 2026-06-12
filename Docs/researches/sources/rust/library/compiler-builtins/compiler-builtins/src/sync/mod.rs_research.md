# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/sync/mod.rs

## Purpose
Selects target-specific implementations for legacy synchronization builtins.

## Important APIs/Data Structures
Conditionally exposes `arm_linux` and `thumbv6k` modules based on target architecture, OS, atomic availability, and feature cfgs.

## Control Flow
There is no runtime control flow. Compile-time cfgs decide which sync backend modules are compiled.

## Dependencies
Depends on target cfg values such as `target_arch`, `target_os`, `target_has_atomic`, and architecture feature flags.

## Integration Points
Imported by `lib.rs` as `pub mod sync`, making any selected `__sync_*` implementations part of compiler-builtins.

## Risks
Cfg mistakes can omit required atomic builtins or compile a backend on unsupported hardware. Duplicate backend inclusion could create symbol conflicts.

## Test/Build Signals
Target matrix builds should confirm module selection for ARM Linux and Thumbv6K cases. Symbol tests should ensure unsupported targets do not expose inappropriate sync symbols.
