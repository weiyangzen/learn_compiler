# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/sys/asm.h

## Purpose
Defines RISC-V assembly register-size and floating-register load/store macros.

## Important APIs/Data Structures
Key macros are `PTRLOG`, `SZREG`, `REG_S`, `REG_L`, `SZFREG`, `FREG_L`, and `FREG_S`, selected by `__riscv_xlen` and floating ABI macros.

## Control Flow
Preprocessor branches choose 64-bit `ld/sd` or 32-bit `lw/sw`, reject unsupported XLEN, and choose `flw/fsw`, `fld/fsd`, or `flq/fsq` for non-soft-float ABIs.

## Dependencies
Depends on compiler-defined RISC-V ABI feature macros.

## Integration Points
Included by RISC-V assembly implementations such as `setjmp.S`, `strcmp.S`, and `memset.S`.

## Risks
Risks are ABI mismatches if register save sizes or floating-register sizes do not match `jmp_buf` and assembly offsets.

## Test/Build Signals
Build signals are successful assembly for RV32/RV64 and soft/single/double/quad float ABI combinations.
