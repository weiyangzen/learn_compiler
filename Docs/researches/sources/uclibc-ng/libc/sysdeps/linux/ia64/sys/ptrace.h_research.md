# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/sys/ptrace.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/sys/ptrace.h` defines IA-64 ptrace request constants, register layouts, and the variadic `ptrace` prototype for the `ia64` port. The file has 134 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `extern long int ptrace (enum __ptrace_request __request`, `...) __THROW;. Important preprocessor definitions include _SYS_PTRACE_H`, `PT_TRACE_ME`, `PT_READ_I`, `PT_READ_D`, `PT_READ_U`, `PT_WRITE_I`, `PT_WRITE_D`, `PT_WRITE_U`, `PT_CONTINUE`, `PT_KILL`, `PT_STEP`, `PT_STEPBLOCK`, `PT_GETSIGINFO`, `PT_GETSIGINFO`, `PT_ATTACH`, `PT_DETACH`, `PT_GETREGS`, `PT_SETREGS. Important data structures and typedefs include enum __ptrace_request`, `struct pt_all_user_regs`, `struct ia64_fpreg fr[128];. The file directly includes or imports #include <features.h>`, `#include <sys/ucontext.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <features.h>`, `#include <sys/ucontext.h>. It also depends on the ia64 Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of ia64` register names and calling conventions.

## Integration Points

The header is part of the public `<sys/...>` ABI surface for the `ia64` port and must match both Linux UAPI expectations and libc consumers such as debuggers, signal code, and context APIs.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `ia64` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
