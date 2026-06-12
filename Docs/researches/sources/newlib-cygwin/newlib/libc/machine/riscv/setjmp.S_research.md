# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/setjmp.S

## Purpose
Implements RISC-V `setjmp` and `longjmp`.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp`. Uses `REG_S/REG_L`, optional `FREG_S/FREG_L`, and saves callee-saved integer registers, stack pointer, return address, and non-soft-float saved FP registers. RVE and Zilsd paths adjust the save set/layout.

## Control Flow
`setjmp` stores register state into `jmp_buf` and returns 0. `longjmp` reloads the saved state, restores FP registers when present, and returns the supplied value or 1 if the supplied value is zero.

## Dependencies
Includes `sys/asm.h` and depends on RISC-V ABI macros for XLEN, RVE, float ABI, Zilsd, and landing pads.

## Integration Points
Provides libc nonlocal-jump support for RISC-V targets.

## Risks
Risks include jmp_buf layout mismatch, special RV32+Zilsd store-pair offsets, and floating ABI save/restore coverage.

## Test/Build Signals
Build RV32/RV64, RVE, soft/single/double/quad float, and Zilsd variants. Runtime tests should verify register preservation and zero/nonzero return semantics.
