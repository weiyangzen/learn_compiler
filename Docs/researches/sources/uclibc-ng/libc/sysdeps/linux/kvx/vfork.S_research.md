# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/vfork.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/vfork.S` implements `vfork` using the architecture syscall convention, usually through `clone` flags equivalent to `CLONE_VM|CLONE_VFORK|SIGCHLD` for the `kvx` Linux uClibc port. The file has 47 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `ENTRY(__vfork)`, `weak_alias(__vfork,vfork)`, `libc_hidden_def(vfork). C function-like declarations or definitions found in the file include scall SYS_ify(clone). Important preprocessor definitions include _SIGNAL_H`, `CLONE_VM`, `CLONE_VFORK`, `CLONE_FLAGS_FOR_VFORK. The file directly includes or imports #include <sys/syscall.h>`, `#include <sysdep.h>`, `#include <bits/signum.h> /* For SIGCHLD */`.

## Control Flow

Execution prepares the vfork syscall arguments, enters the kernel trap/syscall instruction, returns in the parent, and maps kernel errors through the libc syscall error path.

## Dependencies

Direct dependencies are `#include <sys/syscall.h>`, `#include <sysdep.h>`, `#include <bits/signum.h> /* For SIGCHLD */. It also depends on the kvx Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of kvx` register names and calling conventions.

## Integration Points

This source is selected by the `kvx` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Runtime signals include clone/vfork smoke tests that verify parent/child return paths, child stack use, TLS setup if applicable, and errno behavior for invalid arguments.
