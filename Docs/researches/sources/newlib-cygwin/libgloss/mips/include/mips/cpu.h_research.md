# Research: sources/newlib-cygwin/libgloss/mips/include/mips/cpu.h

## Purpose
Public MIPS CPU utility header for cache APIs, CP0 register manipulation, prefetch helpers, memory access macros, cycle delay, and assembler hazard helpers.

## Important APIs/data structures
Declares cache geometry globals and cache/TLB functions. Defines CP0 helper macros for Status, Cause, Count, Compare, Config, ECC, tags, and watch registers when low-level `_mips_mfc0/_mips_mtc0` exist. Provides prefetch/nudge/prepare-for-store and volatile memory get/put macros.

## Control flow
Preprocessor selects 32-bit or 64-bit CP0 headers, MIPS16 attributes, MSA usability, and assembler-only helpers `MIPS_JRHB`, `MIPS_NOMICROMIPS`, and `MIPS_NOMIPS16`.

## Dependencies
Depends on `<sys/types.h>` for C code and `<mips/m32c0.h>` or `<mips/m64c0.h>` depending on `__mips`.

## Integration points
Included throughout HAL and boot code for common MIPS CPU operations.

## Risks
CP0 bit manipulation macros are explicitly non-atomic with respect to interrupts. Header behavior depends on CPU-specific headers defining low-level access macros.

## Test/build signals
Compile C and assembly consumers for MIPS32 and MIPS64, soft/hard float, MIPS16 and non-MIPS16. Runtime tests should check cache APIs and CP0 helper side effects.
