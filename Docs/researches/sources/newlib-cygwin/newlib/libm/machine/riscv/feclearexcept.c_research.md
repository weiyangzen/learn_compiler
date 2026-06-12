# Research: sources/newlib-cygwin/newlib/libm/machine/riscv/feclearexcept.c

## Purpose

`{path}` implements RISC-V `feclearexcept` by clearing selected bits in the `fflags` CSR on hard-float targets.

## Important APIs/Data Structures

- Public entry point: `feclearexcept(int excepts)`.
- Masks input with `FE_ALL_EXCEPT`.
- Uses `csrrc zero, fflags, %0` to atomically clear requested flag bits.
- Compiles to a no-op success return when `__RISCV_HARD_FLOAT` is false.

## Control Flow

The function filters unsupported bits, executes a CSR read-and-clear instruction for hard-float, and returns zero to indicate success. Soft-float builds skip CSR access and still return zero.

## Dependencies

It depends on `<fenv.h>`, `<stddef.h>`, `riscv_math.h`, and assembler support for RISC-V floating-point CSR names.

## Integration Points

This file provides one of the RISC-V fenv APIs listed in `Makefile.inc` and interacts directly with architectural exception flag state.

## Risks

Soft-float no-op success can hide absence of hardware fenv. Incorrect masking or CSR naming would clear unrelated state or fail to assemble. The implementation assumes `FE_*` bits match `fflags` bit positions.

## Test/Build Signals

Build signals include hard-float CSR assembly and soft-float compilation without CSR instructions. Runtime tests should raise each FE flag, clear selected subsets, and verify unrelated flags remain set.
