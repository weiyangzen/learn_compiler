# Research: sources/uclibc-ng/libc/sysdeps/linux/m68k/__longjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/m68k/__longjmp.S` implements the restore half of `longjmp`, reloading saved control registers and callee-saved state from a jump buffer for the `m68k` Linux uClibc port. The file has 26 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.globl __longjmp`, `libc_hidden_def(__longjmp). The file directly includes or imports #include <features.h>`, `#include <jmpbuf-offsets.h>`.

## Control Flow

Execution normalizes the return value so zero becomes one, restores saved stack/register state, and returns to the saved program counter.

## Dependencies

Direct dependencies are `#include <features.h>`, `#include <jmpbuf-offsets.h>. It also depends on the m68k Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of m68k` register names and calling conventions.

## Integration Points

This source is selected by the `m68k` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Jump-buffer or context layout drift can silently corrupt saved registers, stack pointers, signal masks, or unwind behavior.

## Test and Build Signals

Build signal: configure uClibc for `m68k` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include setjmp/longjmp round-trip tests, nonzero return normalization, signal-mask variants, and unwinder checks across saved stack frames.
