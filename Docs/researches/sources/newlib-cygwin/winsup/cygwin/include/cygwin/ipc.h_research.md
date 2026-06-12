# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/ipc.h

## Purpose
Defines common System V IPC permission metadata, IPC command/flag constants, and identifier packing macros shared by message queues, semaphores, and shared memory.

## Important APIs/Data Structures
Important declarations include functions `ftok`; structs `ipc_perm`; typedefs none declared; and macros/constants `IPC_CREAT`, `IPC_EXCL`, `IPC_NOWAIT`, `IPC_KEY_IS_SHMID`, `IPC_PRIVATE`, `IPC_RMID`, `IPC_SET`, `IPC_STAT`, `IPC_INFO`, `IPCID_TO_IX(id)`, `IPCID_TO_SEQ(id)`, `IXSEQ_TO_IPCID(ix,perm)`, `IPC_R`, `IPC_W`, `IPC_M`. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_IPC_H` guard; then imports `sys/types.h`, `stdint.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_IPC_H`, `__cplusplus`, `_KERNEL`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/types.h`, `stdint.h`; Cygwin runtime headers and Newlib type definitions; System V IPC key, permission, and time types.

## Integration Points
Integrates with Cygwin's IPC implementation and exposes POSIX/System V contracts used by applications, libc wrappers, and syscall dispatch code.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
