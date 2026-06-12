# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/i586/exp_all.rs

## Purpose

Implements x87 assembly exponential variants required on x86-32 without SSE2.

## Important APIs/Data Structures

Macro `x87exp!` generates `x87_exp2f`, `x87_exp2`, `x87_exp10f`, `x87_exp10`, `x87_expf`, and `x87_exp`.

## Control Flow

The generated functions load the input, optionally multiply by `log2(base)`, split into integer and fractional parts with `frndint`, compute `2^frac - 1` using `f2xm1`, scale by `fscale`, and store back to the source type.

## Dependencies

Depends on x87 instructions through `core::arch::asm` and the i586 module cfg.

## Integration Points

Selected as a required arch implementation by `exp`, `expf`, `exp2`, `exp2f`, `exp10`, and `exp10f` on `x86_no_sse2`.

## Risks

x87 extended precision can differ by hardware; f64 may have 1 ulp error and stack clobbers must be complete.

## Test/Build Signals

Build on i586/no-SSE2 is essential; comments indicate f32 should be correctly rounded while f64 may be hardware-sensitive.
