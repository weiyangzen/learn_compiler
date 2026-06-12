# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/jmpbuf-offsets.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/jmpbuf-offsets.h` supplies architecture-specific uClibc support for the `metag` Linux port. The file has 7 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `JB_SP`.

## Control Flow

Runtime behavior is provided by assembler entry points or by inclusion into another assembly file; control follows the architecture ABI and the surrounding uClibc syscall/startup conventions.

## Dependencies

It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

This source is selected by the `metag` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

The main risk is architecture ABI drift between this file, the Linux kernel headers, and the generic uClibc code that assumes these definitions.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include setjmp/longjmp round-trip tests, nonzero return normalization, signal-mask variants, and unwinder checks across saved stack frames.
