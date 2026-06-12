# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/syscalls.h

## Purpose

Defines Xtensa inline syscall and assembly syscall argument-routing macros.

## Important APIs/Data Structures

Important macros include `DO_CALL`, `DO_ARGS_0..6`, `LD_ARGS_0..6`, `ASM_ARGS_0..6`, and `INTERNAL_SYSCALL_NCS`. They map C/assembly arguments into Xtensa Linux syscall registers.

## Control Flow

Assembler users expand `DO_CALL` before `syscall`; C users expand `INTERNAL_SYSCALL_NCS` into register variables and inline asm. Argument count controls which registers are populated.

## Dependencies

Depends on `<errno.h>` for C mode, inclusion through `<sys/syscall.h>`, and Xtensa syscall ABI.

## Integration Points

Integrated with `INLINE_SYSCALL`, named syscall wrappers, and architecture assembly stubs.

## Risks

Argument-register mistakes affect all direct syscalls and are especially risky for six-argument calls.

## Test/Build Signals

Signals are compilation of C inline syscall users and runtime syscall tests for 0 through 6 arguments.
