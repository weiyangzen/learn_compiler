# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/crt1.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/crt1.S` defines the process entry sequence for dynamically or statically linked programs on this architecture for the `metag` Linux uClibc port. The file has 75 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.global __start`. The file directly includes or imports `#include <asm/unistd.h>`.

## Control Flow

Control starts at the elf entry symbol, extracts argc/argv/envp from the initial stack or registers, prepares init/fini hooks, and calls `__uclibc_main`.

## Dependencies

Direct dependencies are `#include <asm/unistd.h>`. It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

The object produced from this file is linked into program startup or init/fini sections for `metag` uClibc binaries.

## Risks

Startup code has little safety margin: incorrect stack parsing, GOT setup, or init/fini wiring can prevent every dynamically linked program from starting.

## Test and Build Signals

Build signal: configure uClibc for `metag and compile the sysdeps directory so assembler syntax`, `include paths`, `and aliases are checked. Link/startup signals include building a minimal hello-world binary`, `checking _start`, `_init`, `_fini`, and confirming constructors/destructors execute in order.
