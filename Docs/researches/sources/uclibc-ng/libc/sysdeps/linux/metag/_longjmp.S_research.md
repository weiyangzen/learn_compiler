# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/_longjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/_longjmp.S` implements MetaG longjmp restore support for the exported `__longjmp` path for the `metag` Linux uClibc port. The file has 25 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.global ___longjmp`, `libc_hidden_def(__longjmp)`.

## Control Flow

Execution restores the saved stack/control context from the metag jump buffer and resumes at the saved return address.

## Dependencies

It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

This source is selected by the `metag` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Jump-buffer or context layout drift can silently corrupt saved registers, stack pointers, signal masks, or unwind behavior.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include setjmp/longjmp round-trip tests, nonzero return normalization, signal-mask variants, and unwinder checks across saved stack frames.
