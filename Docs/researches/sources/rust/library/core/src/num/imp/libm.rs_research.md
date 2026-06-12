# Research: sources/rust/library/core/src/num/imp/libm.rs

## Purpose

`libm.rs` declares bindings to selected math functions supplied by the system `libm` or by the `libm` crate through `compiler-builtins`. It provides internal access to C-compatible math routines for core numeric methods.

## Important APIs and Data Structures

- Safe extern functions: `cbrt(f64)`, `cbrtf(f32)`, `fdim(f64, f64)`, and `fdimf(f32, f32)`.
- The declarations are inside an `unsafe extern "C"` block but each function is marked safe to call.

## Control Flow

There is no Rust control flow in this file. Calls are linked to external symbols with standard C ABIs.

## Dependencies

The file depends on platform `libm` availability or compiler-builtins-provided replacements. Correct linkage is handled by the broader Rust build configuration.

## Integration Points

`num::imp::mod.rs` exposes this as `pub(crate) mod libm`, allowing numeric code to call cube-root and positive-difference math functions without duplicating bindings.

## Risks

The safety comment assumes the symbols have standard interfaces and are provided on all supported configurations. Linker failures, ABI mismatch, or platform-specific `libm` behavior would surface in numeric methods that call these bindings.

## Test and Build Signals

Signals include successful core builds across targets with and without system `libm`, plus numeric tests for cube root and `fdim` behavior, especially NaN, infinity, signed zero, and ordinary finite inputs.
