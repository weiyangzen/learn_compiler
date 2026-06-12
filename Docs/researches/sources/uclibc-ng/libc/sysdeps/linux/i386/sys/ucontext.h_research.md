# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sys/ucontext.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sys/ucontext.h` defines i386 `ucontext_t`, general register indices, and floating-point context layout. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_SYS_UCONTEXT_H`, `NGREG`, `REG_GS`, `REG_FS`, `REG_ES`, `REG_DS`, `REG_EDI`, `REG_ESI`, `REG_EBP`, `REG_ESP`, `REG_EBX`, `REG_EDX`, `REG_ECX`, `REG_EAX. Important structures include _libc_fpreg`, `_libc_fpstate`, `ucontext. Typedefs include typedef int greg_t`, `typedef greg_t gregset_t[NGREG]`, `typedef struct _libc_fpstate *fpregset_t`, `typedef struct`, `typedef struct ucontext. Build variables and targets include REG_GS = 0,`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <features.h>`, `#include <signal.h>`, `#include <bits/sigcontext.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is a public `<sys/...>` architecture header used by applications, debuggers, core-dump tooling, or low-level code that needs Linux i386 ABI data structures.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
