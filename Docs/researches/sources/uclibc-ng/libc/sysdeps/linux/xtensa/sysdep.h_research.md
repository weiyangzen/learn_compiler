# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/sysdep.h

## Purpose

Defines core Xtensa assembly/syscall macros used by architecture-specific libc assembly files.

## Important APIs/Data Structures

Important macros include `ENTRY`, `HIDDEN_ENTRY`, `END`, ABI prologue/return helpers, `JUMPTARGET`, FDPIC function descriptor loaders, `PSEUDO`, `PSEUDO_END`, and multiple `SYSCALL_ERROR_HANDLER` variants for TLS, reentrant, FDPIC, and non-reentrant builds.

## Control Flow

The file has preprocessor control flow: selected ABI and libc configuration choose entry sequences, syscall error paths, and PIC/FDPIC call-target handling that expand into assembly in each including source.

## Dependencies

Depends on `common/sysdep.h`, `<sys/syscall.h>`, assembler mode, Xtensa ABI macros, and libc configuration macros such as `_LIBC_REENTRANT` and `USE___THREAD`.

## Integration Points

This is the central integration point for Xtensa assembly wrappers, startup code, context code, and syscall implementations.

## Risks

Macro regressions propagate widely. A wrong errno handler or `JUMPTARGET` expansion can break every syscall wrapper or FDPIC call path.

## Test/Build Signals

Signals are full Xtensa sysdeps assembly builds across call0/windowed, PIC/FDPIC, and TLS configurations.
