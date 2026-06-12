# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/dfaddsub.s

## Purpose
This Hexagon assembly file implements double-precision add and subtract runtime routines.

## Important APIs/Data Structures
It exports `__hexagon_adddf3` and `__hexagon_subdf3`, with aliases `__qdsp_adddf3`, `__hexagon_fast_adddf3`, `__hexagon_fast2_adddf3`, `__qdsp_subdf3`, `__hexagon_fast_subdf3`, and `__hexagon_fast2_subdf3`.

## Control Flow
The add path extracts exponents, classifies operands with `dfclass`, orders operands by exponent/absolute magnitude, aligns significands, applies signed addition/subtraction, converts back with `convert_d2df`, and handles overflow/underflow, zero, infinities, subnormals, and NaNs through labeled side paths. The subtract entry toggles the sign bit of the second operand and jumps to the add implementation.

## Dependencies
It depends on Hexagon double-float instructions such as `dfclass`, `dfcmp.eq`, `convert_d2df`, `convert_df2sf`, `convert_sf2df`, register pairs, and the user status register `USR` for rounding/exception behavior.

## Integration Points
`hexagon.rs` includes this file with `global_asm!`, providing Hexagon-specific implementations of double add/sub compiler runtime symbols.

## Risks
Floating-point exceptional cases, rounding mode handling through `USR`, signed zero, subnormal paths, and NaN invalid handling are all assembly-level and difficult to audit. Alias names must remain synchronized with compiler expectations.

## Test/Build Signals
Hexagon target assembly/link success validates syntax and symbol availability. Behavioral confidence requires Hexagon runtime tests for double add/sub edge cases, especially abnormal labels.
