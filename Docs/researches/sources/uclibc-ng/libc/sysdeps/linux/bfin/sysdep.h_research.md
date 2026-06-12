# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/sysdep.h

## Purpose
Defines core bfin assembler macros for syscall stubs, entry labels, return handling, and ABI-specific register shuffling.

## Important APIs / Data Structures
Key macros/constants: `__BFIN_SYSDEP_H__`, `ENTRY`, `ENDPROC`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `common/sysdep.h`.

## Integration Points
Integrated as an architecture-specific support file in the bfin sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
