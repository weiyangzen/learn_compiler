# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/dffma.s

## Purpose
Implements Hexagon fused double multiply-add entry points `__hexagon_fmadf4` and `__hexagon_fmadf5`, with `__qdsp_fmadf5` as an alias. The routine computes a fused `a * b + c` result with single rounding.

## Important APIs/Data Structures
Inputs are carried in paired registers `r1:0`, `r3:2`, and `r5:4`; output is `r1:0`. The code uses explicit frame allocation to preserve `r17:16` and `r19:18`, wide integer multiply/add/subtract sequences for the extended product, `dfclass` for operand classes, and `USR` for floating status and rounding behavior.

## Control Flow
The normal path builds extended significands for `a` and `b`, multiplies into multiword partial products, aligns operand `c`, adds or subtracts according to signs, normalizes the result, rounds, and returns. `.Lfma_ovf_unf`, `.Lpossible_unf0`, `.Lfma_ovf`, and `.Ladd_yields_zero` handle magnitude and rounding boundary cases. Abnormal inputs branch through `.Lfma_abnormal_ab` and `.Lfma_abnormal_c` for denormals, infinities, zeros, NaNs, and invalid combinations.

## Dependencies
Depends on Hexagon packetized assembly, double classification/conversion instructions, integer multiword arithmetic, stack frame instructions, and the sibling double multiply symbol `__hexagon_muldf3` for one abnormal `c` path.

## Integration Points
Provides compiler runtime FMA symbols for Hexagon codegen and QDSP compatibility. It is part of the same floating builtin family as `dfmul.s`, `dfdiv.s`, and `dfsqrt.s`.

## Risks
FMA correctness is sensitive because multiplication and addition must remain fused. Risks include incorrect cancellation sign, lost sticky bits, denormal normalization errors, invalid infinity combinations, and stack-frame save/restore mistakes on early returns.

## Test/Build Signals
Assembly should export both FMA names and the QDSP alias. Tests should include cancellation to signed zero, `inf * 0 + c`, NaN propagation, subnormal products, overflow/underflow boundaries, and comparisons against hardware/libm fused FMA semantics.
