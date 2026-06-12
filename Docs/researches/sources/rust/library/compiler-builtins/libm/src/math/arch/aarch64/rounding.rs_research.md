# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/aarch64/rounding.rs

## Purpose

Implements aarch64 round-to-integral operations using side-effect-free NEON instructions.

## Important APIs/Data Structures

`rintf16`, `rintf`, and `rint` use `frintn` inline assembly for f16/f32/f64 as cfg allows.

## Control Flow

Each function executes `frintn` in place and returns the rounded register value.

## Dependencies

Depends on `core::arch::asm`; f16 depends on `f16_enabled` and `fp16` target feature.

## Integration Points

Re-exported by the aarch64 module and selected by public rint paths through arch dispatch.

## Risks

The file explicitly chooses Rust/LLVM round-to-nearest behavior rather than C fenv-sensitive `frintx`; changing that affects semantic expectations.

## Test/Build Signals

Build on aarch64/NEON and fp16 configurations; tests should compare round-even cases and confirm no fenv side effects are assumed.
