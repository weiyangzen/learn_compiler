# Research: sources/newlib-cygwin/libgloss/mips/include/mips/fgregdef.h

## Purpose
Names MIPS floating-point registers by ABI role for assembly code. It gives readable aliases for result, argument, temporary, and saved FPU registers.

## Important APIs/Data Structures
Defines aliases such as `fv0`, `fv1`, `fa0`, `fa1`, `ft0` through temporary ranges, and `fs0` through saved ranges. The saved/temporary mapping changes for 64-bit FPR mode and for N32/N64 versus O32.

## Control Flow
The file is entirely macro selection. It first defines result and argument aliases, then branches on `__mips_fpr == 64`; inside that branch it further checks `_MIPS_SIM` against `_ABIN32` and `_ABI64`.

## Dependencies
Depends on compiler ABI macros `_MIPS_SIM`, `_ABIN32`, `_ABI64`, and `__mips_fpr`. It has no includes and no runtime state.

## Integration Points
Used by MIPS assembly sources that need ABI-consistent floating-point register names. It complements `regdef.h`, which names general-purpose registers.

## Risks
Several aliases encode ABI contracts; mixing an object assembled for one ABI with another can silently use the wrong preserved or argument registers. The file also contains `$f35` aliases, which look unusual and should be checked against assembler acceptance for the intended target.

## Test/Build Signals
Build signals are assembler acceptance under O32, N32, N64, FP32, and FP64 configurations. Runtime tests would need ABI call-boundary checks for FP argument passing and callee-saved preservation.
