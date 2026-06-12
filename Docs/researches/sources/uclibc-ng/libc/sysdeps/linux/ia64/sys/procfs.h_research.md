# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/sys/procfs.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/sys/procfs.h` defines ELF core-dump and `/proc` register/status types for this architecture for the `ia64` port. The file has 129 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `_SYS_PROCFS_H`, `ELF_NGREG`, `ELF_NFPREG`, `NGREG`, `ELF_PRARGSZ. Important data structures and typedefs include struct elf_siginfo`, `typedef unsigned long elf_greg_t;`, `typedef elf_greg_t elf_gregset_t[ELF_NGREG];`, `typedef struct ia64_fpreg elf_fpreg_t;`, `typedef elf_fpreg_t elf_fpregset_t[ELF_NFPREG];`, `typedef elf_greg_t greg_t;`, `typedef elf_gregset_t gregset_t;`, `typedef elf_fpregset_t fpregset_t;`, `struct elf_prstatus`, `struct elf_siginfo pr_info; /* Info associated with signal. */`, `struct sigaltstack pr_altstack; /* Alternate stack info. */`, `struct sigaction pr_action; /* Signal action for current sig. */. The file directly includes or imports #include <features.h>`, `#include <signal.h>`, `#include <sys/time.h>`, `#include <sys/types.h>`, `#include <sys/ucontext.h>`, `#include <sys/user.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <features.h>`, `#include <signal.h>`, `#include <sys/time.h>`, `#include <sys/types.h>`, `#include <sys/ucontext.h>`, `#include <sys/user.h>. It also depends on the ia64 Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of ia64` register names and calling conventions.

## Integration Points

The header is part of the public `<sys/...>` ABI surface for the `ia64` port and must match both Linux UAPI expectations and libc consumers such as debuggers, signal code, and context APIs.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `ia64` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
