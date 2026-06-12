# Research: sources/newlib-cygwin/newlib/libm/machine/riscv/ef_sqrt.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/riscv/ef_sqrt.c` provides the RISC-V hardware `__ieee754_sqrtf` implementation for `float` square root when the target has a sufficiently capable floating-point extension, otherwise it includes the generic fdlibm source.

## Important APIs/Data Structures

- Entry point: `__ieee754_sqrtf(float x)`.
- Hardware instruction: `fsqrt.s`.
- Feature guard: `defined(__RISCV_HARD_FLOAT) && __RISCV_HARD_FLOAT >= 32`.
- Fallback source: `../../math/ef_sqrt.c`.

## Control Flow

The hard-float path executes `fsqrt.s` with floating-register constraints and returns the result. The fallback path textually includes the generic Newlib square-root implementation for soft-float or insufficient FP-width targets.

## Dependencies

It depends on `<math.h>`, `math_config.h`, `riscv_math.h`, GCC RISC-V inline assembly constraints, and the generic fdlibm fallback source.

## Integration Points

The file is selected by RISC-V `Makefile.inc` and supplies the machine override used by public sqrt wrappers and dependent libm routines.

## Risks

The feature guard must distinguish single and double FP extension availability. Hardware exception behavior and NaN propagation should match fdlibm expectations, and fallback inclusion must avoid duplicate symbols.

## Test/Build Signals

Build signals include `{instr}` assembling only for compatible hard-float multilibs and fallback compilation for soft-float. Runtime tests should compare negative, zero, subnormal, normal, infinity, and NaN inputs with expected exception flags.
