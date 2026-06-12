# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/sys/ucontext.h

## Purpose
Defines avr32 public `<sys/ucontext.h>` ABI structures and constants exposed to applications, debuggers, core-file readers, or low-level libc callers.

## Important APIs / Data Structures
Data structures: `sigcontext`, `ucontext. Key macros/constants: _SYS_UCONTEXT_H`, `NGREG`, `R0`, `R1`, `R2`, `R3`, `R4`, `R5`, `R6`, `R7`, `R8`, `R9`, `R10`, `R11`, `R12`, `R13`, `R14`, `R15`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `features.h`, `signal.h`, `sys/procfs.h`, `bits/sigcontext.h`.

## Integration Points
Included directly by applications and libc internals that need public system ABI declarations; layout must match kernel/user ABI expectations for this architecture.

## Risks
Context structures are sensitive to stack alignment, PC/LR placement, signal-mask handling, and floating-point state preservation. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: getcontext/makecontext/swapcontext tests with linked contexts and signal masks should round-trip register and stack state. No source-local test harness is present in the listed file.
