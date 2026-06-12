# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/clone.S` implements the low-level `clone` wrapper for thread/process creation on this architecture for the `metag` Linux uClibc port. The file has 80 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.global __clone. Important preprocessor definitions include CLONE_VM`, `CLONE_THREAD`, `__CLONE_METAG_LOAD_TP`, `__CLONE_METAG_LOAD_TP. The file directly includes or imports #include <asm/errno.h>`, `#include <asm/unistd.h>`.

## Control Flow

Execution validates required arguments, rearranges abi registers into kernel syscall order, performs the clone syscall, and in the child invokes the requested function before exiting.

## Dependencies

Direct dependencies are `#include <asm/errno.h>`, `#include <asm/unistd.h>. It also depends on the metag Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of metag` register names and calling conventions.

## Integration Points

This source is selected by the `metag` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include clone/vfork smoke tests that verify parent/child return paths, child stack use, TLS setup if applicable, and errno behavior for invalid arguments.
