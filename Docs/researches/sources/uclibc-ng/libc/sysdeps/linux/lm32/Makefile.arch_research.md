# Research: sources/uclibc-ng/libc/sysdeps/linux/lm32/Makefile.arch

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/lm32/Makefile.arch` enumerates the C and assembly sources that participate in the `lm32` libc sysdeps build. The file has 9 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

This file is intentionally small and contributes its ABI surface through its filename/placement and linker or include-time role rather than many local declarations.

## Control Flow

There is no runtime control flow. Build-time flow is controlled by source-list assignments: `CSRC-y :=`, `SSRC-y := clone.S setjmp.S __longjmp.S vfork.S`.

## Dependencies

It also depends on the `lm32` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `lm32` register names and calling conventions.

## Integration Points

This file is included by `sources/uclibc-ng/libc/sysdeps/linux/lm32/Makefile` and is the main integration point between the `lm32` sysdeps sources and the uClibc top-level build graph. selected by `lm32/Makefile.arch`, which builds clone, setjmp, longjmp, and vfork assembly for LM32.

## Risks

Incorrect source-list conditions can omit required low-level objects or build optional APIs without their configuration guards.

## Test and Build Signals

Build signal: configure uClibc for `lm32` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked.
