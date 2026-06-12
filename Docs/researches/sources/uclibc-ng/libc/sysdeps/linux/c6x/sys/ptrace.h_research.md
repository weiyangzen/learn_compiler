# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/sys/ptrace.h

## Purpose
Defines c6x public `<sys/ptrace.h>` ABI structures and constants exposed to applications, debuggers, core-file readers, or low-level libc callers.

## Important APIs / Data Structures
Key macros/constants: `_SYS_PTRACE_H`, `PT_TRACE_ME`, `PT_READ_I`, `PT_READ_D`, `PT_READ_U`, `PT_WRITE_I`, `PT_WRITE_D`, `PT_WRITE_U`, `PT_CONTINUE`, `PT_KILL`, `PT_STEP`, `PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`, `PT_ATTACH`, `PT_DETACH`, `PT_GETFPXREGS`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `features.h`.

## Integration Points
Included directly by applications and libc internals that need public system ABI declarations; layout must match kernel/user ABI expectations for this architecture.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
