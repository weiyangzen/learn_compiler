# Research: sources/uclibc-ng/libc/sysdeps/linux/lm32/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/lm32/clone.S` implements the low-level `clone` wrapper for thread/process creation on this architecture for the `lm32` Linux uClibc port. The file has 52 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `.global clone. C function-like declarations or definitions found in the file include calli HIDDEN_JUMPTARGET(_exit). Important preprocessor definitions include _ERRNO_H. The file directly includes or imports #include <features.h>`, `#include <sys/syscall.h>`, `#include <bits/errno.h>`.

## Control Flow

Execution validates required arguments, rearranges abi registers into kernel syscall order, performs the clone syscall, and in the child invokes the requested function before exiting.

## Dependencies

Direct dependencies are `#include <features.h>`, `#include <sys/syscall.h>`, `#include <bits/errno.h>. It also depends on the lm32 Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of lm32` register names and calling conventions.

## Integration Points

This source is selected by the `lm32` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `lm32` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include clone/vfork smoke tests that verify parent/child return paths, child stack use, TLS setup if applicable, and errno behavior for invalid arguments.
