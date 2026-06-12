# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/x86/fma.rs

## Purpose

Provides x86 runtime-selected fused multiply-add using FMA, FMA4, or generic fallback.

## Important APIs/Data Structures

`fma`, `fmaf`, unsafe helpers for FMA/FMA4 instruction forms, and fallback functions calling generic round-to-nearest implementations.

## Control Flow

Public functions use `select_once!` to cache a function pointer based on detected CPU flags, then call the chosen assembly or fallback implementation.

## Dependencies

Depends on `core::arch::asm`, x86 feature detection, generic FMA algorithms, `Round`, and `select_once`.

## Integration Points

Re-exported by `arch/x86/mod.rs` and selected by public `fma` wrappers on SSE2-capable x86 targets.

## Risks

Instruction choice must be gated by runtime CPU/OS support; fallback must preserve one-rounding semantics when hardware FMA is absent.

## Test/Build Signals

Feature-detection tests plus public `math/fma.rs` regression tests are the main signals.
