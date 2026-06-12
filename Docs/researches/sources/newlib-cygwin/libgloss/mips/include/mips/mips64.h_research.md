# Research: sources/newlib-cygwin/libgloss/mips/include/mips/mips64.h

## Purpose
Provides MIPS64 intrinsic macros for doubleword bit counting, byte swapping, and bit-field insert/extract.

## Important APIs/Data Structures
Defines `mips_dclo`, `_mips64r2_dshd`, `_mips64r2_dsbh`, `_mips64r2_bswapd`, `_mips64r2_dins`, and `_mips64r2_dext`.

## Control Flow
Macros evaluate arguments into local temporaries and emit inline assembly such as `dclo`, `dshd`, `dsbh`, `dins`, and `dext`. The doubleword byte swap composes `dsbh` and `dshd`.

## Dependencies
Depends on MIPS64-capable compiler/assembler support and GCC statement expressions. Release-2-specific macros require matching ISA flags.

## Integration Points
Included by `m64c0.h` as part of the 64-bit HAL CP0 interface. Callers use it for efficient low-level bit manipulation without libc helpers.

## Risks
Using these macros on non-MIPS64 or pre-r2 targets can fail at assembly time. Bit positions and sizes are constrained by instruction encodings and are passed as immediate operands.

## Test/Build Signals
Compile for MIPS64r2+ and compare macro results against portable C for representative bit patterns, including boundary insert/extract positions.
