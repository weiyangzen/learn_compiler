# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/sem.h

## Purpose
Provides SPARC64 libc internal `<bits/sem.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `SEM_UNDO=0x1000`, `GETPID=11`, `GETVAL=12`, `GETALL=13`, `GETNCNT=14`, `GETZCNT=15`, `SETVAL=16`, `SETALL=17`, `_SEM_SEMUN_UNDEFINED=1`, `SEM_STAT=18`, `SEM_INFO=19. Data structures/types include semid_ds`, `ipc_perm`, `seminfo`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `sys/types.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
