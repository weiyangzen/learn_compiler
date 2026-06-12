# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/fastmath2_dlib_asm.s

## Purpose
Provides Hexagon fast-math helper routines for double-width internal arithmetic and conversions: `__hexagon_fast2_dadd_asm`, `__hexagon_fast2_dsub_asm`, `__hexagon_fast2_dmpy_asm`, `__hexagon_fast2_qd2f_asm`, and `__hexagon_fast2_f2qd_asm`.

## Important APIs/Data Structures
The routines use packed register pairs for extended fixed-point or quasi-double values, high/low halfword extraction, vector multiply/accumulate instructions, and direct return in registers. Conversion helpers bridge internal qd-style representations and floating encodings.

## Control Flow
Add/sub routines align operands by exponent-like fields, shift the smaller operand, add or subtract, normalize, and return. Multiply builds partial products and saturates or handles denormals through local labels. Conversion functions perform range checks and produce max/min or denormal results through `.Lmax`, `.Lmin`, and `.Lminqd`.

## Dependencies
Depends on Hexagon vector/packed arithmetic instructions and ordinary symbol directives. It is standalone assembly without the `FUNCTION_BEGIN` macro.

## Integration Points
These helpers support Hexagon fast2 floating runtime paths used by compiler-builtins or linked target libraries. Their names are direct integration contracts with Hexagon code generation or assembly callers.

## Risks
The internal number format is implicit in register layout, so changes require exact ABI knowledge. Saturation, denormal, and conversion boundary labels are high-risk for off-by-one exponent errors.

## Test/Build Signals
Build should assemble all five exported functions. Validation should compare helper outputs through callers using fast2 double add, subtract, multiply, and conversion boundary cases, especially saturation and tiny values.
