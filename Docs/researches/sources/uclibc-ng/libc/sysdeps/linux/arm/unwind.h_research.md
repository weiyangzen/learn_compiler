# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/unwind.h

## Purpose
Declares the ARM EHABI unwinding ABI types, reason codes, actions, and helper prototypes used by exception/unwind consumers.

## Important APIs / Data Structures
C entry points or helpers: `_Unwind_decode_target2`, `_Unwind_GetGR`, `_Unwind_SetGR. Data structures: _Unwind_Control_Block`, `_Unwind_Context`, `anonymous struct. Key macros/constants: UNWIND_ARM_H`, `__ARM_EABI_UNWINDER__`, `_UA_SEARCH_PHASE`, `_UA_CLEANUP_PHASE`, `_UA_HANDLER_FRAME`, `_UA_FORCE_UNWIND`, `_UA_END_OF_STACK`, `_URC_NO_REASON`, `_Unwind_Exception`, `_Unwind_GetIP`, `_Unwind_SetIP`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Exports or defines `_Unwind_decode_target2`, `_Unwind_GetGR`, `_Unwind_SetGR` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
Main risk is architecture drift: compiler, kernel, or loader ABI changes can invalidate assumptions that are not checked on non-target hosts.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
