# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/clone.S` implements the low-level `clone` wrapper for thread/process creation on this architecture for the `kvx` Linux uClibc port. The file has 100 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `ENTRY (__clone). C function-like declarations or definitions found in the file include scall SYS_ify(clone)`, `scall SYS_ify(exit). Important preprocessor definitions include _ERRNO_H. The file directly includes or imports #include <sysdep.h>`, `#include <bits/errno.h>`.

## Control Flow

Execution validates required arguments, rearranges abi registers into kernel syscall order, performs the clone syscall, and in the child invokes the requested function before exiting.

## Dependencies

Direct dependencies are `#include <sysdep.h>`, `#include <bits/errno.h>. It also depends on the kvx Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of kvx` register names and calling conventions.

## Integration Points

This source is selected by the `kvx` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include clone/vfork smoke tests that verify parent/child return paths, child stack use, TLS setup if applicable, and errno behavior for invalid arguments.
