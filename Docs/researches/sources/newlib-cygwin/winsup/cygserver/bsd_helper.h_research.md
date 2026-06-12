# Research: sources/newlib-cygwin/winsup/cygserver/bsd_helper.h

## Purpose
This header declares the compatibility surface between Cygwin's cygserver code and BSD-derived SysV IPC code. It supplies tunable types, kernel-like allocation and copy macros, security globals, IPC lifecycle hooks, VM object wrappers, and configuration fetch APIs.

## Important APIs/Data Structures
`enum tun_bool_t` represents undefined, false, and true tunable values. Macros include `TUNABLE_INT_FETCH`, `TUNABLE_BOOL_FETCH`, `sys_malloc`, `sys_free`, `jail_sysvipc_allowed`, `jailed`, `copyin`, `copyout`, and `vm_pager_allocate`. Declarations cover `support_sharedmem`, `support_msgqueues`, `support_semaphores`, `sec_all_nih`, `securityinit`, `win_copyin`, `win_copyout`, `ipcperm`, `suser`, `adjust_identity_info`, `ipc_p_vmspace`, `ipcexit_creat_hookthread`, `ipcinit`, `ipcunload`, and VM/tunable helpers.

## Control Flow
The header itself has no executable flow. Its macros rewrite BSD-style calls into cygserver-specific helper calls; for example, `copyin(a,b,c)` uses the local `td` variable and `vm_pager_allocate` maps to `_vm_pager_allocate`.

## Dependencies
It includes `<sys/types.h>` and `<sys/syslog.h>`, and it references Windows types such as `SECURITY_ATTRIBUTES`, `HANDLE`, and `TOKEN_INFORMATION_CLASS`, plus BSD/Cygwin types such as `thread`, `proc`, `ipc_perm`, `vmspace`, and `vm_object_t`.

## Integration Points
BSD IPC implementation files include this header to avoid invasive rewrites of kernel helper calls. The exported declarations are implemented primarily in `bsd_helper.cc`.

## Risks
Several macros depend on names in the caller's lexical scope, especially `td` and `mode`. This keeps imported BSD code small but makes the macros fragile and hard to reason about from the header alone. `sys_malloc` discards some arguments and uses `panic`, so allocation behavior is not a general malloc replacement.

## Test/Build Signals
Build success of cygserver IPC sources is the main signal that the compatibility declarations match their implementations and call sites. Macro misuse generally appears as compile errors in imported IPC modules.
