# Research: sources/uclibc-ng/libc/sysdeps/linux/lm32/crt1.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/lm32/crt1.S` defines the process entry sequence for dynamically or statically linked programs on this architecture for the `lm32` Linux uClibc port. The file has 21 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.globl _start`.

## Control Flow

Control starts at the elf entry symbol, extracts argc/argv/envp from the initial stack or registers, prepares init/fini hooks, and calls `__uclibc_main`.

## Dependencies

It also depends on the `lm32` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `lm32` register names and calling conventions.

## Integration Points

The object produced from this file is linked into program startup or init/fini sections for `lm32` uClibc binaries.

## Risks

Startup code has little safety margin: incorrect stack parsing, GOT setup, or init/fini wiring can prevent every dynamically linked program from starting.

## Test and Build Signals

Build signal: configure uClibc for `lm32 and compile the sysdeps directory so assembler syntax`, `include paths`, `and aliases are checked. Link/startup signals include building a minimal hello-world binary`, `checking _start`, `_init`, `_fini`, and confirming constructors/destructors execute in order.
