# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/ipc.h

## Purpose
Provides SPARC64 libc internal `<bits/ipc.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `IPC_CREAT=01000`, `IPC_EXCL=02000`, `IPC_NOWAIT=04000`, `IPC_RMID=0`, `IPC_SET=1`, `IPC_STAT=2`, `IPC_INFO=3`, `IPC_PRIVATE=((__key_t) 0). Data structures/types include ipc_perm`.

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
