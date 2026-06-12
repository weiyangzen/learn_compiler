# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/bfin_sram.h

## Purpose
Declares the public Blackfin SRAM allocation/free interface and memory-bank selector constants.

## Important APIs / Data Structures
Key macros/constants: `__BFIN_SRAM_H__`, `L1_INST_SRAM`, `L1_DATA_A_SRAM`, `L1_DATA_B_SRAM`, `L1_DATA_SRAM`, `L2_SRAM`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `features.h`, `sys/types.h`.

## Integration Points
Integrated as an architecture-specific support file in the bfin sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Main risk is architecture drift: compiler, kernel, or loader ABI changes can invalidate assumptions that are not checked on non-target hosts.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
