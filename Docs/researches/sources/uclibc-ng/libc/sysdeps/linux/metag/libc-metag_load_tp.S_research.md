# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/libc-metag_load_tp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/libc-metag_load_tp.S` imports the MetaG thread-pointer loading helper from the dynamic loader tree for libc thread startup use for the `metag` Linux uClibc port. The file has 7 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

The file directly includes or imports `#include <ldso/ldso/metag/metag_load_tp.S>`.

## Control Flow

Control flow is delegated to the included loader assembly and is pulled in only for native-thread builds.

## Dependencies

Direct dependencies are `#include <ldso/ldso/metag/metag_load_tp.S>`. It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

This source is selected by the `metag` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

The main risk is architecture ABI drift between this file, the Linux kernel headers, and the generic uClibc code that assumes these definitions.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked.
