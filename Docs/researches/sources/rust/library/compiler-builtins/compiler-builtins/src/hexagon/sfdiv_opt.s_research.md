# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/sfdiv_opt.s

## Purpose
Implements optimized Hexagon single-precision division as `__hexagon_divsf3`, with QDSP and fast-math aliases.

## Important APIs/Data Structures
Inputs and output are single registers. The routine uses Hexagon single-precision reciprocal estimate/refinement instructions, single multiply operations, and fixup instructions for exceptional floating-point cases.

## Control Flow
The fast path computes a reciprocal approximation of the divisor, performs refinement steps, multiplies by the dividend, and applies target fixup logic before returning. The compact routine relies on hardware floating operations to handle most classification details.

## Dependencies
Depends on Hexagon single-precision floating instructions and function macros from `func_macro.s`.

## Integration Points
Used for compiler-emitted `f32` division libcalls on Hexagon. Aliases provide `__qdsp_divsf3`, `__hexagon_fast_divsf3`, and `__hexagon_fast2_divsf3` symbol names.

## Risks
Approximation/refinement order determines last-bit correctness. Exceptional values, subnormals, and rounding modes depend on Hexagon fixup semantics, so changes should be validated on target hardware or an accurate simulator.

## Test/Build Signals
Tests should compare against IEEE `f32` division for normal values, subnormals, signed zero, infinities, NaNs, divide-by-zero, overflow/underflow, and rounding boundaries. Object inspection should confirm all aliases.
