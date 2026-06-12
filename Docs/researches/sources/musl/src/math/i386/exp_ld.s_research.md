# Research: sources/musl/src/math/i386/exp_ld.s

## Purpose
This assembly file contains the shared i386 x87 long-double exponential routines used by `expl`, `exp2l`, and `expm1l`. It is the double-precision architecture-specific implementation selected instead of the generic C file on i386 builds.

## Important APIs/Data Structures
Functions/symbols: `expm1l, exp2l, __exp2l`. Precision/family: double-precision `exp_ld`. no large local data tables; behavior is encoded directly in control flow or x87 instructions.

## Control Flow
Control flow is a short x87 stack program: load arguments from the i386 cdecl stack, use x87 arithmetic/control-word instructions, branch around special ranges when needed, and return the result in `st(0)`.

## Dependencies
No C includes; assembly depends on the i386 System V ABI and x87 instruction set. Internal/helper references observed: fabs.

## Integration Points
exports or defines `expm1l, exp2l, __exp2l`; exposes hidden internal symbols for other libm objects; overrides the generic implementation for i386 architecture builds

## Risks
Risk centers on x87 control-word state, stack depth, cdecl argument offsets, and matching the generic C semantics for NaNs, signed zero, exceptions, and rounding modes.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; assemble and link on i386, then run ABI/rounding-mode smoke tests that exercise the exported symbol. Source size signal: 93 lines, so review depth should match the concentrated numerical surface rather than raw file size.
