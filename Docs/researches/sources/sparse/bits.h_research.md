# Research: sources/sparse/bits.h

## Purpose
This header supplies inline integer bit manipulation and extension helpers.

## Important APIs/data structures
Functions include `sign_bit`, `sign_mask`, `bits_mask`, `zero_extend`, `sign_extend`, `sign_extend_safe`, `bits_extend`, `is_power_of_2`, and `log2_exact`.

## Control flow
The helpers construct masks from bit widths, apply zero/sign extension, detect powers of two, and compute exact log2 via compiler builtin leading-zero count.

## Dependencies
It depends on compiler support for `__builtin_clzl`.

## Integration points
Sparse expression evaluation, constant folding, and type-size logic can use these helpers for consistent integer semantics.

## Risks
Calling with `size == 0` or too large a width can shift by invalid amounts. `log2_exact` assumes the input is a nonzero exact power of two, as documented.

## Test/build signals
Compile checks validate builtin availability. Unit or validation cases around integer constants are the behavioral signal.
