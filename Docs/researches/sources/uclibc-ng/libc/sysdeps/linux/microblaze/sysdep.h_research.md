# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/sysdep.h

## Purpose

This header defines microblaze assembly support macros for uClibc syscall and function-entry stubs.

## Important APIs and Data Structures

Important macros include `ALIGNARG`, `ASM_SIZE_DIRECTIVE`, `ENTRY`, `END`, `L`, `SYSCALL_ERROR_LABEL`, `DO_CALL`, `PSEUDO`, `PSEUDO_END`, `PSEUDO_NOERRNO`, `PSEUDO_END_NOERRNO`, `PSEUDO_ERRVAL`, `PSEUDO_END_ERRVAL`, `ret_NOERRNO`, `ret_ERRVAL`, `SYSCALL_ERROR_LABEL_DCL`, `SYSCALL_ERROR_HANDLER`.

## Control Flow

Assembly files include the header, expand entry/pseudo macros into global symbols, issue the architecture syscall instruction, check architecture-specific error indicators, and route failures to the configured errno handler.

## Dependencies

It depends on `common/sysdep.h`, architecture assembler syntax, Linux syscall numbering through `SYS_ify`, and uClibc errno helpers.

## Integration Points

It integrates all microblaze hand-written assembly syscall wrappers with the generic uClibc symbol, alias, hidden-visibility, and errno conventions.

## Risks

Macro mistakes have broad blast radius because every wrapper expands them. PIC/non-PIC errno handling, stack frame sizing, and return-value conventions are especially sensitive.

## Test/Build Signals

Build signals are successful assembly of all microblaze `.S` files in PIC and static configurations, plus runtime syscall smoke tests that exercise success and errno paths.
