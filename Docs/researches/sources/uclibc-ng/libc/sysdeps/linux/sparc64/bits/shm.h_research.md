# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/shm.h

## Purpose
Provides SPARC64 libc internal `<bits/shm.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `SHM_R=0400`, `SHM_W=0200`, `SHM_RDONLY=010000`, `SHM_RND=020000`, `SHM_REMAP=040000`, `SHM_LOCK=11`, `SHM_UNLOCK=12`, `SHMLBA=(__getpagesize ())`, `SHM_STAT=13`, `SHM_INFO=14`, `SHM_DEST=01000`, `SHM_LOCKED=02000. Data structures/types include unsigned`, `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `bits/types.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
