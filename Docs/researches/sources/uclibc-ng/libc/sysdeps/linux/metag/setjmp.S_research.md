# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/setjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/setjmp.S` implements the architecture-specific save half of `setjmp`/`sigsetjmp`, preserving callee state in the ABI-defined jump buffer for the `metag` Linux uClibc port. The file has 52 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.global __setjmp`, `.global _setjmp`, `.global ___sigsetjmp`.

## Control Flow

Execution stores return address, stack/global state, preserved integer and floating registers, then tail-calls or branches into signal-mask saving when requested.

## Dependencies

It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

This source is selected by the `metag` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Jump-buffer or context layout drift can silently corrupt saved registers, stack pointers, signal masks, or unwind behavior.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include setjmp/longjmp round-trip tests, nonzero return normalization, signal-mask variants, and unwinder checks across saved stack frames.
