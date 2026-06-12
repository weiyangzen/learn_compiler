# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/sfsqrt_opt.s

## Purpose
Implements optimized Hexagon single-precision square root as `__hexagon_sqrtf`, with QDSP and fast-math aliases.

## Important APIs/Data Structures
The routine operates on single-register `f32` bit patterns and uses Hexagon square-root approximation/refinement and fixup instructions. Return value is in `r0`.

## Control Flow
The code computes an initial square-root-related approximation, refines it with floating operations, applies final fixups for exceptional inputs, and returns. The function is intentionally compact and delegates much special-case behavior to the target instructions.

## Dependencies
Depends on Hexagon single-precision floating hardware instructions and `FUNCTION_BEGIN`/`FUNCTION_END` macro expansion.

## Integration Points
Provides runtime support for `sqrtf`/`__sqrtsf2`-style lowering through the Hexagon symbol set `__hexagon_sqrtf`, `__qdsp_sqrtf`, `__hexagon_fast_sqrtf`, and `__hexagon_fast2_sqrtf`.

## Risks
Correctness depends on hardware fixup semantics for negative inputs, NaNs, zeros, infinities, and subnormals. Approximation sequence changes can affect final rounding.

## Test/Build Signals
Build should export all aliases. Tests should include perfect squares, near-halfway rounding cases, subnormals, `+0.0`, `-0.0`, infinity, NaN, and negative finite inputs.
