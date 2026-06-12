# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/__longjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/__longjmp.S` implements the restore half of `longjmp`, reloading saved control registers and callee-saved state from a jump buffer for the `kvx` Linux uClibc port. The file has 53 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `ENTRY(__longjmp)`, `libc_hidden_def(__longjmp). Important preprocessor definitions include _SETJMP_H`, `_ASM. The file directly includes or imports #include <sysdep.h>`, `#include <bits/setjmp.h>`, `#include <libc-symbols.h>`.

## Control Flow

Execution normalizes the return value so zero becomes one, restores saved stack/register state, and returns to the saved program counter.

## Dependencies

Direct dependencies are `#include <sysdep.h>`, `#include <bits/setjmp.h>`, `#include <libc-symbols.h>. It also depends on the kvx Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of kvx` register names and calling conventions.

## Integration Points

This source is selected by the `kvx` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Jump-buffer or context layout drift can silently corrupt saved registers, stack pointers, signal masks, or unwind behavior.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include setjmp/longjmp round-trip tests, nonzero return normalization, signal-mask variants, and unwinder checks across saved stack frames.
