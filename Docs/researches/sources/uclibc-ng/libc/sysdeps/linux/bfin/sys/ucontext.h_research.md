# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/sys/ucontext.h

## Purpose
Defines bfin public `<sys/ucontext.h>` ABI structures and constants exposed to applications, debuggers, core-file readers, or low-level libc callers.

## Important APIs / Data Structures
Data structures: `anonymous struct`, `ucontext. Key macros/constants: _SYS_UCONTEXT_H`, `NGREG`, `REG_R0`, `REG_R1`, `REG_R2`, `REG_R3`, `REG_R4`, `REG_R5`, `REG_R6`, `REG_R7`, `REG_P0`, `REG_P1`, `REG_P2`, `REG_P3`, `REG_P4`, `REG_P5`, `REG_USP`, `REG_A0W`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `features.h`, `signal.h`.

## Integration Points
Included directly by applications and libc internals that need public system ABI declarations; layout must match kernel/user ABI expectations for this architecture.

## Risks
Context structures are sensitive to stack alignment, PC/LR placement, signal-mask handling, and floating-point state preservation. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: getcontext/makecontext/swapcontext tests with linked contexts and signal masks should round-trip register and stack state. No source-local test harness is present in the listed file.
