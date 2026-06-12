# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/shm.h

## Purpose
Defines common Linux/uClibc SysV shared memory ABI for use behind the public header guarded by `_SYS_SHM_H. In this subset it supplies shmid_ds`, `shminfo`, and shared memory flags.

## Important APIs/Data Structures
Important extracted symbols include `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`, `shmatt_t`, `SHM_R`, `SHM_W`, `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, `SHM_LOCK`, `SHM_UNLOCK`, `SHMLBA`, `SHM_STAT`, `SHM_INFO`, `SHM_DEST`, and 3 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_SYS_SHM_H`, `__USE_MISC`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<bits/types.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

