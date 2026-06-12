# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/pipe.S

## Purpose

This file implements the MIPS `pipe` syscall wrapper, adapting the historical MIPS two-register return convention into the POSIX `int pipefd[2]` interface.

## Important APIs and Data Structures

The public symbol is `pipe`, hidden for libc. It invokes `__NR_pipe`, reads file descriptors from `v0` and `v1` on success, stores them through the pointer in `a0`, and jumps to `__syscall_error` on failure.

## Control Flow

The wrapper sets up GP for PIC, executes `syscall`, checks `a3` for the MIPS error flag, stores the two returned descriptors into `pipefd[0]` and `pipefd[1]`, returns zero, or passes the errno in `v0` to the common error helper.

## Dependencies

It depends on `<sys/asm.h>`, `<asm/unistd.h>`, `<sys/regdef.h>`, and the MIPS kernel pipe return ABI.

## Integration Points

It integrates the public `pipe(2)` libc API with old MIPS kernel syscall semantics that do not return the descriptor pair through user memory directly.

## Risks

The output pointer is assumed valid by the kernel/libc contract; wrong store order breaks callers. PIC GP setup must be valid before jumping to `__syscall_error`.

## Test/Build Signals

Build signals are successful assembly and hidden symbol export. Runtime signals are pipe creation, descriptor usability for read/write, and failure behavior under fd exhaustion.
