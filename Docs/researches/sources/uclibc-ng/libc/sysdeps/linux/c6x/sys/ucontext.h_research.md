# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/sys/ucontext.h

## Purpose
Defines c6x public `<sys/ucontext.h>` ABI structures and constants exposed to applications, debuggers, core-file readers, or low-level libc callers.

## Important APIs / Data Structures
Data structures: `sigcontext`, `ucontext. Key macros/constants: _SYS_UCONTEXT_H`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `features.h`, `signal.h`, `bits/sigcontext.h`.

## Integration Points
Included directly by applications and libc internals that need public system ABI declarations; layout must match kernel/user ABI expectations for this architecture.

## Risks
Context structures are sensitive to stack alignment, PC/LR placement, signal-mask handling, and floating-point state preservation. Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. Runtime signal: getcontext/makecontext/swapcontext tests with linked contexts and signal masks should round-trip register and stack state. No source-local test harness is present in the listed file.
