# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/msg.h

## Purpose
Declares System V message queue types, control structures, kernel-only inspection structures, and the `msgctl`, `msgget`, `msgrcv`, and `msgsnd` APIs.

## Important APIs/Data Structures
Important declarations include functions `msgctl`, `msgget`, `msgrcv`, `msgsnd`; structs `msqid_ds`, `ipc_perm`, `msg`, `msginfo`, `msg_info`; typedefs `msgqnum_t`, `msglen_t`; and macros/constants `MSG_NOERROR`, `MSG_STAT`, `MSG_INFO`, `msg_stime`, `msg_rtime`, `msg_ctime`. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_MSG_H` guard; then imports `cygwin/ipc.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_MSG_H`, `__cplusplus`, `_KERNEL`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `cygwin/ipc.h`; Cygwin runtime headers and Newlib type definitions; System V IPC key, permission, and time types.

## Integration Points
Integrates with Cygwin's IPC implementation and exposes POSIX/System V contracts used by applications, libc wrappers, and syscall dispatch code.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values; IPC smoke tests should create, query, and remove the relevant object type.
