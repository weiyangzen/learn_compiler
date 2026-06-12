# Research: sources/uclibc-ng/libc/sysdeps/linux/m68k/sys/procfs.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/m68k/sys/procfs.h` defines ELF core-dump and `/proc` register/status types for this architecture for the `m68k` port. The file has 125 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `_SYS_PROCFS_H`, `ELF_NGREG`, `ELF_PRARGSZ. Important data structures and typedefs include typedef unsigned long elf_greg_t;`, `typedef elf_greg_t elf_gregset_t[ELF_NGREG];`, `typedef struct user_m68kfp_struct elf_fpregset_t;`, `struct elf_siginfo`, `struct elf_prstatus`, `struct elf_siginfo pr_info; /* Info associated with signal. */`, `struct timeval pr_utime; /* User time. */`, `struct timeval pr_stime; /* System time. */`, `struct timeval pr_cutime; /* Cumulative user time. */`, `struct timeval pr_cstime; /* Cumulative system time. */`, `struct elf_prpsinfo`, `typedef void *psaddr_t;. The file directly includes or imports #include <features.h>`, `#include <sys/time.h>`, `#include <sys/types.h>`, `#include <sys/user.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <features.h>`, `#include <sys/time.h>`, `#include <sys/types.h>`, `#include <sys/user.h>. It also depends on the m68k Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of m68k` register names and calling conventions.

## Integration Points

The header is part of the public `<sys/...>` ABI surface for the `m68k` port and must match both Linux UAPI expectations and libc consumers such as debuggers, signal code, and context APIs.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `m68k` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
