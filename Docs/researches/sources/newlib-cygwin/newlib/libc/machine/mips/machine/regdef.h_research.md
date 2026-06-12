# Research: sources/newlib-cygwin/newlib/libc/machine/mips/machine/regdef.h

## Purpose

`regdef.h` defines symbolic names for MIPS general-purpose registers for use by handwritten assembly.

## Important APIs and Data Structures

Important definitions map ABI names such as `zero`, `AT`, `v0`, `a0`-`a7`, `t0`-`t9`, `s0`-`s8`, `gp`, `sp`, `fp`, and `ra` to numeric registers. It also defines raw aliases `r0` through `r31`.

## Control Flow

There is no runtime flow. Preprocessor conditionals choose the argument and temporary-register naming split for N32/N64/EABI versus O32-style ABIs.

## Dependencies

The header depends on `_MIPS_SIM` and ABI constants such as `_ABIN32`, `_ABI64`, and `_ABIEABI` being defined by the toolchain headers.

## Integration Points

MIPS assembly implementations include this file to use readable register names while still producing exact numeric register references.

## Risks

A wrong ABI branch would make assembly use the wrong registers for arguments or temporaries, causing immediate calling-convention breakage.

## Test and Build Signals

Build signals are successful preprocessing under all MIPS ABIs. Review generated assembly or disassembly to confirm expected argument registers for O32 versus N32/N64.
