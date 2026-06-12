# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/dfminmax.s

## Purpose
Implements Hexagon double-precision minimum and maximum builtins, `__hexagon_mindf3` and `__hexagon_maxdf3`, with QDSP aliases. These are small runtime helpers for floating min/max lowering.

## Important APIs/Data Structures
The routines use double register pairs `r1:0` and `r3:2`, Hexagon double comparisons (`dfcmp.gt`, `dfcmp.eq`), class checks for NaN handling (`dfclass`), and `mux`/conditional moves to select the returned payload.

## Control Flow
Each function first checks for unordered or NaN-related cases, then performs the relevant greater-than comparison and chooses one operand. Equality handling distinguishes signed-zero cases by inspecting sign bits and selecting the proper payload for min or max. Results return in `r1:0`.

## Dependencies
Depends on Hexagon floating compare/class instructions and assembler symbol directives. It does not call out to other routines.

## Integration Points
Used when Hexagon codegen expects compiler-builtins symbols for double min/max operations. The `__qdsp_*` aliases preserve compatibility with Qualcomm DSP naming.

## Risks
The main risk is semantic mismatch for NaNs and signed zero, where min/max behavior differs across language and hardware conventions. Because the file is short, any predicate inversion would directly swap results.

## Test/Build Signals
Build should emit four public symbol names across two implementations. Tests should cover normal ordered pairs, equal values, `+0.0` vs `-0.0`, quiet/signaling NaNs as representable by the target, and alias resolution.
