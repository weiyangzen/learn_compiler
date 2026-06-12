# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/bfin_fixed_code.h

## Purpose
Declares Blackfin fixed-code atomic helper call sites and inline wrappers for compare-exchange and arithmetic bitwise atomics.

## Important APIs / Data Structures
C entry points or helpers: `bfin_atomic_xchg32`, `bfin_atomic_cas32`, `bfin_atomic_add32`, `bfin_atomic_sub32`, `bfin_atomic_ior32`, `bfin_atomic_and32`, `bfin_atomic_xor32. Key macros/constants: __BFIN_FIXED_CODE_H__`, `bfin_atomic_inc32`, `bfin_atomic_dec32`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `stdint.h`, `asm/fixed_code.h`.

## Integration Points
Exports or defines `bfin_atomic_xchg32`, `bfin_atomic_cas32`, `bfin_atomic_add32`, `bfin_atomic_sub32`, `bfin_atomic_ior32`, `bfin_atomic_and32`, `bfin_atomic_xor32` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the bfin port.

## Risks
Main risk is architecture drift: compiler, kernel, or loader ABI changes can invalidate assumptions that are not checked on non-target hosts.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
