# Research: sources/newlib-cygwin/libgloss/mips/regs.S

## Purpose
Provides assembly register aliases, kernel segment constants, CP0 register aliases, status/config bits, and cache operation encodings for older MIPS libgloss assembly files.

## Important APIs/Data Structures
Defines GPR aliases (`zero`, `v0`, `a0`, `t0`, `s0`, `gp`, `sp`, `ra`), FP aliases (`fp0`, `fp1`), `K0BASE`, `K1BASE`, `PHYS_TO_K1`, CP0 names like `C0_COUNT`, `C0_SR`, `C0_CAUSE`, `C0_EPC`, `C0_PRID`, and cache op encodings such as `INDEX_INVALIDATE_I`, `HIT_WRITEBACK_D`, and `HIT_WRITEBACK_INVALIDATE_SD`.

## Control Flow
There is no executable code. Preprocessor selection changes KSEG base width for MIPS64 versus non-MIPS64.

## Dependencies
Depends on assembler preprocessing and `__mips64`. No includes are used.

## Integration Points
Included by `pmon.S` and `vr4300.S` to share legacy register and cache constants.

## Risks
Definitions overlap with newer headers such as `regdef.h` and `m32c0.h`; double inclusion could conflict. `PHYS_TO_K1` casts through `unsigned`, which is not suitable for all 64-bit physical address cases.

## Test/Build Signals
Assemble consumers under 32-bit and 64-bit targets. Cache op constants should be validated by code review against the ISA encoding.
