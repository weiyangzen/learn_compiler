# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/sysdep.h

## Purpose
Defines core arm assembler macros for syscall stubs, entry labels, return handling, and ABI-specific register shuffling.

## Important APIs / Data Structures
Assembly/exported symbols: `C_SYMBOL_NAME`, `name. Key macros/constants: _LINUX_ARM_SYSDEP_H`, `SWI_BASE`, `SYS_ify`, `ALIGNARG`, `ASM_TYPE_DIRECTIVE`, `ASM_SIZE_DIRECTIVE`, `NO_UNDERSCORES`, `PLTJMP`, `LOADREGS`, `RETINSTR`, `DO_RET`, `ENTRY`, `END`, `syscall_error`, `mcount`, `PSEUDO`, `PSEUDO_RET`, `ret. Kernel syscall references: syscall_name`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `common/sysdep.h`, `bits/arm_bx.h`, `sys/syscall.h. Depends on Linux syscall numbers/semantics for syscall_name`.

## Integration Points
Exports or defines `C_SYMBOL_NAME`, `name` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
