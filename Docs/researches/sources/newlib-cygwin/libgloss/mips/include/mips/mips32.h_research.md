# Research: sources/newlib-cygwin/libgloss/mips/include/mips/mips32.h

## Purpose
Provides user-level MIPS32 intrinsic macros for bit counting, byte swapping, bit-field insert/extract, and hazard-barrier return sequences.

## Important APIs/Data Structures
Defines `mips_clo`, `mips_dclz`, `mips_dclo`, `mips_dctz`, `_mips32r2_wsbh`, `_mips32r2_bswapw`, `_mips32r2_ins`, `_mips32r2_ext`, and ISA-mode-specific `mips32_jr_hb`.

## Control Flow
Each macro expands to inline assembly. `mips32_jr_hb` has several branches for architecture revision, microMIPS, and MIPS16 handling, choosing either a direct `jr.hb` sequence or encoded words/halfwords.

## Dependencies
Depends on GCC inline assembly, target ISA revision, `__mips16`, and `__mips_micromips`. Some macros require MIPS32r2 instructions.

## Integration Points
Included by `m32c0.h` and `mt.h`. Used by low-level HAL code that needs instruction-level primitives without a function call.

## Risks
Instruction availability is target-sensitive. The encoded `jr.hb` sequences must match assembler mode and relocation expectations. Macros evaluate arguments through temporary locals, but still perform low-level operations with few safety checks.

## Test/Build Signals
Compile under MIPS32r1/r2/r6, MIPS16, and microMIPS where applicable. Unit tests can compare bit-count/byteswap/insert/extract results against C reference functions.
