# Research: sources/uclibc-ng/libc/sysdeps/linux/lm32/vfork.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/lm32/vfork.S` implements `vfork` using the architecture syscall convention, usually through `clone` flags equivalent to `CLONE_VM|CLONE_VFORK|SIGCHLD` for the `lm32` Linux uClibc port. The file has 42 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.global __vfork`, `weak_alias(__vfork,vfork). Important preprocessor definitions include _ERRNO_H`, `_SIGNAL_H`, `CLONE_VM`, `CLONE_VFORK. The file directly includes or imports #include <features.h>`, `#include <bits/errno.h>`, `#include <asm/unistd.h>`, `#include <bits/signum.h>`.

## Control Flow

Execution prepares the vfork syscall arguments, enters the kernel trap/syscall instruction, returns in the parent, and maps kernel errors through the libc syscall error path.

## Dependencies

Direct dependencies are `#include <features.h>`, `#include <bits/errno.h>`, `#include <asm/unistd.h>`, `#include <bits/signum.h>. It also depends on the lm32 Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of lm32` register names and calling conventions.

## Integration Points

This source is selected by the `lm32` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `lm32` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include clone/vfork smoke tests that verify parent/child return paths, child stack use, TLS setup if applicable, and errno behavior for invalid arguments.
