# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/bswap.rs

## Purpose

`bswap.rs` provides the x86_64 `_bswap64` byte-swap intrinsic.

## Important APIs/Data Structures

The single public API is `pub const fn _bswap64(x: i64) -> i64`, implemented via `x.swap_bytes()`. It carries stable x86 SIMD attributes and an unstable const-eval marker.

## Control Flow

Control flow is direct: accept a signed 64-bit value, perform a byte-order reversal using the primitive integer method, and return the signed result with the original bit pattern reversed by byte.

## Dependencies

Dependencies are Rust core integer methods and `stdarch_test::assert_instr` in tests.

## Integration Points

The module is re-exported by `x86_64/mod.rs`; the intrinsic is also referenced by the x86 missing-intrinsic skip list because similar names exist across vendor headers.

## Risks

Risks are low, but signed interpretation can confuse callers if they expect unsigned formatting, and instruction-selection assertions must keep recognizing the generated `bswap`.

## Test/Build Signals

Build/test signals are const compilation and the local test module asserting both functional byte order and `assert_instr(bswap)` codegen.
