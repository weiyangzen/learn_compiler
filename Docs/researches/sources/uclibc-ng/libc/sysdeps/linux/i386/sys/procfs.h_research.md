# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sys/procfs.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sys/procfs.h` defines i386 ELF core-dump and `/proc` register data structures. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_SYS_PROCFS_H`, `ELF_NGREG`, `ELF_PRARGSZ. Important structures include user_fpregs_struct`, `user_fpxregs_struct`, `elf_siginfo`, `elf_prstatus`, `timeval`, `elf_prpsinfo. Typedefs include typedef unsigned long elf_greg_t`, `typedef elf_greg_t elf_gregset_t[ELF_NGREG]`, `typedef struct user_fpregs_struct elf_fpregset_t`, `typedef struct user_fpxregs_struct elf_fpxregset_t`, `typedef void *psaddr_t`, `typedef elf_gregset_t prgregset_t`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <features.h>`, `#include <sys/time.h>`, `#include <sys/types.h>`, `#include <sys/user.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is a public `<sys/...>` architecture header used by applications, debuggers, core-dump tooling, or low-level code that needs Linux i386 ABI data structures.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
