# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/sync/thumbv6k.rs

## Purpose
Implements legacy `__sync_*` atomic builtins for Thumbv6K-style ARM targets using exclusive load/store instructions.

## Important APIs/Data Structures
Defines barrier helpers, an `Atomic` trait-like macro implementation for supported integer widths, `atomic_rmw`, and macro generators for RMW and compare-exchange symbols. Uses `ldrex`/`strex` instruction variants and includes `arm_thumb_shared.rs`.

## Control Flow
Generated atomic operations call a generic retry loop: load exclusive, compute the new value, store exclusive, retry on failure, and return either the old or new value as required. `__sync_synchronize` emits a fence/barrier.

## Dependencies
Depends on ARM/Thumb inline assembly, `#[instruction_set(arm::a32)]` for CP15 barrier support, exclusive monitor semantics, and shared macro invocations.

## Integration Points
Selected by `sync/mod.rs` for Thumbv6K-capable targets needing software legacy atomics. Exports the same `__sync_*` set as the ARM Linux backend.

## Risks
Inline assembly constraints, memory clobbering, and barrier strength must match atomic ordering expectations. Exclusive loops can livelock if used on unsupported memory or if cfgs select this backend incorrectly.

## Test/Build Signals
Build should compile for the Thumbv6K target cfg. Runtime tests should cover each generated operation under contention, compare-exchange success/failure, memory barriers, and byte/halfword/word widths.
