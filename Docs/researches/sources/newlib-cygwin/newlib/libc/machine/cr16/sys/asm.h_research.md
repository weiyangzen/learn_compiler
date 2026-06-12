# Research: sources/newlib-cygwin/newlib/libc/machine/cr16/sys/asm.h

## Purpose
Defines CR16 C inline-assembly intrinsics for arithmetic, logical, load/store, interrupt, bit, shift, multiply, and processor-register operations.

## Important APIs/Data Structures
Important APIs are macro functions such as `_addb_`, `_addw_`, `_di_`, `_ei_`, `_loadw_`, `_storw_`, `_storm_`, `_tbit_`, `_wait_`, and `_mtgpr_`. They expand to GCC `__asm__` with register/memory constraints and condition-code clobbers where needed.

## Control Flow
There is no runtime flow in the header; each macro emits a single instruction or short instruction sequence at the call site. Conditional definitions adapt interrupt-disable behavior for `__CR16C__` by adding a required `nop`.

## Dependencies
Depends on GCC-style inline assembly, CR16 instruction mnemonics, and caller discipline for immediate ranges as warned in the header.

## Integration Points
Included by CR16 system headers and low-level code needing direct instruction access. `syscall.h` uses it for exception/service entry helpers.

## Risks
Risks include incorrect constraints, missing `volatile` or clobbers, unchecked immediate ranges, duplicated macro definitions, and compiler incompatibility outside GCC-like toolchains.

## Test/Build Signals
Build signals come from compiling CR16 code that includes the header and exercises representative macros. Tests should inspect generated assembly for memory and condition-code sensitive operations.
