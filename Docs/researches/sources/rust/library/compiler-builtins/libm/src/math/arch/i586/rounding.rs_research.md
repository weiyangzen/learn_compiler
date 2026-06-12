# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/i586/rounding.rs

## Purpose

Provides x87 rounding operations for i586 targets without SSE2.

## Important APIs/Data Structures

`ceil(f64)`, `floor(f64)`, and `rint(f64)` using `fld`, `frndint`, FPU control-word save/restore, and memory stores.

## Control Flow

Ceil/floor save the FPU control word into scratch space, load a modified rounding-control word, round with `frndint`, restore the original control word, and store the result; rint uses the current/default rounding mode directly.

## Dependencies

Depends on `core::arch::asm` and x87 control-word semantics.

## Integration Points

Selected by public `ceil`, `floor`, and `rint` as required arch paths under `x86_no_sse2`.

## Risks

Scratching through the input pointer, restoring the control word, and declaring all x87 stack clobbers are correctness-critical.

## Test/Build Signals

Build under i586/no-SSE2 and wrapper tests for ceil/floor/rint are the relevant signals; comments note future `asm_const` cleanup.
