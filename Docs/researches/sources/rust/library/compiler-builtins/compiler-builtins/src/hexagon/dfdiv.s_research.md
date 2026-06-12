# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/dfdiv.s

## Purpose
Implements the Hexagon double-precision division builtin `__hexagon_divdf3`, with aliases for `__qdsp_divdf3`, `__hexagon_fast_divdf3`, and `__hexagon_fast2_divdf3`. It provides the target-specific replacement for the generic compiler-rt/libgcc double division entry point.

## Important APIs/Data Structures
The ABI uses paired integer registers as 64-bit double payloads: dividend in `r1:0`, divisor in `r3:2`, and result in `r1:0`. Hexagon floating helpers such as `dfclass`, `sfrecipa`, `sfmpy`, `convert_d2df`, `convert_df2sf`, and `convert_sf2df` are the core operations. The `USR` register is used to set floating exception and rounding state.

## Control Flow
The fast path accepts normal operands, extracts exponents and mantissas, forms a single-precision reciprocal seed, refines it with multiply-subtract iterations, computes quotient bits, rounds, and returns. Overflow and underflow route through `.Ldiv_ovf_unf`, `.Lpossible_unf2`, and `.Ldiv_ovf`. Abnormal operands dispatch through `.Ldiv_abnormal` to zero, infinity, NaN, or invalid-result handlers; denormals are normalized and re-enter at `.Ldenorm_continue`.

## Dependencies
Depends on Hexagon floating-point classification/conversion instructions, integer double-register arithmetic, and assembler support for `.global`, `.type`, `.size`, and packet syntax.

## Integration Points
Selected by the Hexagon compiler-builtins build for double division symbols that LLVM emits. The aliases support QDSP and fast-math symbol names expected by Hexagon toolchains.

## Risks
IEEE-754 edge cases are concentrated in hand-written branches: signed zero, infinity over infinity, zero divisor, denormal rounding, NaN propagation, and `USR` exception bits. Register-pair mistakes or alias drift would cause ABI-level miscompiles.

## Test/Build Signals
Build should assemble for `target_arch = "hexagon"` and export all aliases. Runtime tests should compare against IEEE double division across normal, subnormal, overflow, underflow, divide-by-zero, invalid, NaN, and rounding-mode cases.
