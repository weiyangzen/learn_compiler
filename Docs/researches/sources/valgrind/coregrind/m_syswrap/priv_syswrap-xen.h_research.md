# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-xen.h

## Purpose
This header declares the private syscall wrapper template for Xen hypercalls. It isolates Xen-specific wrapper declaration from the generic and OS-specific syscall catalogs.

## Important APIs/Data Structures
The single important declaration is `DECL_TEMPLATE(xen, hypercall)`, which expands to `vgSysWrap_xen_hypercall_before` and `vgSysWrap_xen_hypercall_after` prototypes.

## Control Flow
The header has no executable flow. Syscall table or platform code can bind Xen hypercall entries to the declared wrapper functions.

## Dependencies
It includes `priv_types_n_macros.h` for `DECL_TEMPLATE` and therefore depends on the common syscall wrapper function signature using `ThreadId`, `SyscallArgLayout`, `SyscallArgs`, `SyscallStatus`, and flags.

## Integration Points
This file connects Xen hypercall handling to the same PRE/POST wrapper model as normal syscalls. It can be included by Linux/Xen-specific syscall table code that needs to expose hypercall behavior to Valgrind tools.

## Risks
Hypercalls differ from ordinary syscalls in privilege and argument semantics. Treating them as normal syscalls without accurate memory/register tracking can hide guest-visible effects or miss tool notifications.

## Test/Build Signals
Build signals include successful resolution of Xen wrapper symbols in configurations that enable Xen handling. Runtime signals should cover hypercall wrapper entry, argument tracking, and correct completion/failure status propagation.
