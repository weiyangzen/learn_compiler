# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/sys/ptrace.h

## Purpose

This header defines microblaze ptrace request/register constants and structures for `<sys/ptrace.h>` consumers.

## Important APIs and Data Structures

Macros: `_SYS_PTRACE_H`, `PT_TRACE_ME`, `PT_READ_I`, `PT_READ_D`, `PT_READ_U`, `PT_WRITE_I`, `PT_WRITE_D`, `PT_WRITE_U`, `PT_CONTINUE`, `PT_KILL`, `PT_STEP`, `PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`, `PT_ATTACH`, `PT_DETACH`, `PT_SYSCALL`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no runtime control flow. The preprocessor exposes constants and types selected by feature macros, then callers pass them to the generic `ptrace` API.

## Dependencies

It depends on kernel ptrace ABI values, uClibc feature macros, and public sys/ptrace include ordering.

## Integration Points

It integrates debugger/tracer applications with the Linux kernel ptrace interface on this architecture.

## Risks

Incorrect numeric request values or register layouts can make debuggers corrupt tracee state. Compatibility aliases must match kernel headers.

## Test/Build Signals

Build signals are include tests for `<sys/ptrace.h>`. Runtime signals are ptrace attach/read/write register tests on MicroBlaze.
