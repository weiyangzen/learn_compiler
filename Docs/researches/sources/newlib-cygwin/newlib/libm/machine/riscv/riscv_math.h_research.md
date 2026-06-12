# Research: sources/newlib-cygwin/newlib/libm/machine/riscv/riscv_math.h

## Purpose
This header centralizes the RISC-V libm hard-float feature tests and IEEE-754 class masks used by the machine-specific math entry points. It turns compiler target macros such as `__riscv_flen`, `__riscv_zfinx`, and `__riscv_zdinx` into the local `__RISCV_HARD_FLOAT` capability value, then exposes lightweight wrappers for RISC-V `fclass` instructions.

## Important APIs/Data Structures
The important exported definitions are `__RISCV_HARD_FLOAT`, the `FCLASS_*` bit masks, and the inline helpers none. The class masks model the ten result bits produced by RISC-V `fclass.s` and `fclass.d`, including signed zero, normal, subnormal, infinity, signaling NaN, and quiet NaN categories.

## Control Flow
The file is entirely preprocessor-driven. It first checks whether a RISC-V floating-point or Zfinx-style target is available, selects a 32-bit or 64-bit hard-float level, defines class-bit constants, and conditionally emits `_fclass_d` or `_fclass_f` only when the target can execute the matching scalar instruction.

## Dependencies
This header depends on compiler-provided RISC-V target macros and inline assembly constraints for scalar floating-point operands. It has no C library include of its own, so consumers are expected to include their public math/fenv headers separately.

## Integration Points
The RISC-V `s_*`, `sf_*`, and fenv source files include this header to decide whether to use target instructions or fall back to generic libm code. Classification wrappers feed `fpclassify`, `isinf`, `isnan`, and `finite` implementations.

## Risks
The preprocessor conditions assume the compiler accurately advertises FLEN and Zfinx/Zdinx support. A mismatch can either omit optimized entry points or compile inline assembly for unavailable instructions. The helper functions also rely on the expected RISC-V `fclass` bit layout.

## Test/Build Signals
Build coverage should compile this header under hard-float 32-bit, hard-float 64-bit, and no-hard-float configurations. Runtime signals are correct classification of infinities, zeros, normals, subnormals, signaling NaNs, and quiet NaNs through the consumers that use `_fclass_f` and `_fclass_d`.
