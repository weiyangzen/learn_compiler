# Research: sources/rust/compiler/rustc_serialize/src/int_overflow.rs

## Purpose
This file provides arithmetic helpers for hot compiler serialization paths where overflow is still a bug but always-on overflow checks are too expensive in distributed rustc builds. It defines addition and subtraction traits that use normal checked debug-overflow behavior when `debug_assertions` are enabled, and wrapping arithmetic otherwise.

## Important APIs/Data Structures
`DebugStrictAdd` exposes `debug_strict_add(self, other) -> Self`. `DebugStrictSub` exposes `debug_strict_sub(self, other) -> Self`. The local macros `impl_debug_strict_add!` and `impl_debug_strict_sub!` implement both traits for all primitive signed and unsigned integer widths from 8 bits through 128 bits plus pointer-sized integers.

## Control Flow
Each implementation branches on `cfg!(debug_assertions)`. Debug builds evaluate `self + other` or `self - other`, preserving Rust's overflow checks under debug assertions. Non-debug-assertion builds use `wrapping_add` or `wrapping_sub`, avoiding overflow-check overhead in hot loops.

## Dependencies
The file depends only on core/std primitive integer methods and compile-time configuration. It has no external crate dependencies and no imports.

## Integration Points
`leb128.rs` uses `DebugStrictAdd` to update byte counters and shifts in tight encoding/decoding loops. `opaque.rs` uses `DebugStrictAdd` for encoder positions and buffer cursors. The traits are public through `rustc_serialize::int_overflow`, so other compiler crates may use the same policy when depending on `rustc_serialize`.

## Risks
The release-mode behavior can hide arithmetic overflow by wrapping; callers must only use these helpers where the surrounding invariants already bound the values. Divergence between debug and non-debug behavior means bugs may appear as panics in debug builds but as corrupt positions or wrapped shifts in optimized builds. Adding implementations for new integer-like types should preserve the same policy.

## Test/Build Signals
There are no direct tests in this file. Coverage comes indirectly from LEB128 and opaque encoder tests that exercise counter increments, buffer positions, and decoder shifts. Build signals include successful compilation of macro-generated implementations for all primitive integer types.
