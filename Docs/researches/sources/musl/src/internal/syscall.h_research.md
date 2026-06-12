# Research: sources/musl/src/internal/syscall.h

## Purpose

Centralizes musl's raw Linux syscall dispatch macros, cancellation-point syscall variants, socketcall fallback, and architecture compatibility rewrites for legacy syscall names.

## Important APIs/Data Structures

Functions and aliases: `__alt_socketcall`.

Macros/constants: `_INTERNAL_SYSCALL_H`, `SYSCALL_RLIM_INFINITY`, `SYSCALL_MMAP2_UNIT`, `__SYSCALL_LL_PRW(x)`, `__scc(X)`, `__syscall1(n,a)`, `__syscall2(n,a,b)`, `__syscall3(n,a,b,c)`, `__syscall4(n,a,b,c,d)`, `__syscall5(n,a,b,c,d,e)`, `__syscall6(n,a,b,c,d,e,f)`, `__syscall7(n,a,b,c,d,e,f,g)`, `__SYSCALL_NARGS_X(a,b,c,d,e,f,g,h,n,...)`, `__SYSCALL_NARGS(...)`, `__SYSCALL_CONCAT_X(a,b)`, `__SYSCALL_CONCAT(a,b)`, `__SYSCALL_DISP(b,...)`, `__syscall(...)`, and 134 more.

Kernel/syscall identifiers: `SYS_socketcall`, `SYS_getuid32`, `SYS_lchown`, `SYS_getuid`, `SYS_getgid`, `SYS_geteuid`, `SYS_getegid`, `SYS_setreuid`, `SYS_setregid`, `SYS_getgroups`, `SYS_setgroups`, `SYS_fchown`, `SYS_setresuid`, `SYS_getresuid`, `SYS_setresgid`, `SYS_getresgid`, `SYS_chown`, `SYS_setuid`, and 111 more.

## Control Flow

The file is organized around conditional compatibility paths, iteration over tables/lists, 2 return site(s).

## Dependencies

Direct includes: `<features.h>`, `<errno.h>`, `<sys/syscall.h>`, `"syscall_arch.h"`.

Kernel boundary: `SYS_socketcall`, `SYS_getuid32`, `SYS_lchown`, `SYS_getuid`, `SYS_getgid`, `SYS_geteuid`, `SYS_getegid`, `SYS_setreuid`, `SYS_setregid`, `SYS_getgroups`, `SYS_setgroups`, `SYS_fchown`, `SYS_setresuid`, `SYS_getresuid`, `SYS_setresgid`, `SYS_getresgid`, `SYS_chown`, `SYS_setuid`, and 111 more.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `__alt_socketcall` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
