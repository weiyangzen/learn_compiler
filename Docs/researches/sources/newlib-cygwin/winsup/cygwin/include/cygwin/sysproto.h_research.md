# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/sysproto.h

## Purpose
Defines syscall argument wrapper structures for System V IPC entry points used by generated or shared syscall dispatch code.

## Important APIs/Data Structures
Important declarations include functions none declared; structs `msgctl_args`, `msqid_ds`, `msgget_args`, `msgrcv_args`, `msgsnd_args`, `semctl_args`, `semget_args`, `semop_args`, `sembuf`, `shmat_args`, `shmctl_args`, `shmid_ds`, `shmdt_args`, `shmget_args`, `semun`; typedefs none declared; and macros/constants none declared. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_SYSPROTO_H` guard; then imports `sys/types.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_SYSPROTO_H`, `__cplusplus`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `sys/types.h`; Cygwin runtime headers and Newlib type definitions; System V IPC key, permission, and time types.

## Integration Points
Integrates with Cygwin's IPC implementation and exposes POSIX/System V contracts used by applications, libc wrappers, and syscall dispatch code.

## Risks
structure and typedef changes can break ABI or binary compatibility; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures.
