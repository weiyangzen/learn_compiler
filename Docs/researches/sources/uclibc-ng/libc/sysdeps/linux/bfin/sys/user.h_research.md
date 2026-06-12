# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/sys/user.h

## Purpose
Defines bfin public `<sys/user.h>` ABI structures and constants exposed to applications, debuggers, core-file readers, or low-level libc callers.

## Important APIs / Data Structures
Data structures: `user_bfinfp_struct`, `user_regs_struct`, `user. Key macros/constants: _SYS_USER_H`, `NBPG`, `UPAGES`, `HOST_TEXT_START_ADDR`, `HOST_STACK_END_ADDR`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Included directly by applications and libc internals that need public system ABI declarations; layout must match kernel/user ABI expectations for this architecture.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
