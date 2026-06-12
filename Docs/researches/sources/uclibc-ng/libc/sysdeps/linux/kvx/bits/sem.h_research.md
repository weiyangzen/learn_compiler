# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/sem.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/sem.h defines System V semaphore command constants`, `semid_ds`, `seminfo`, `and the optional semun union contract. The file has 84 source lines and belongs to work item group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `SEM_UNDO`, `GETPID`, `GETVAL`, `GETALL`, `GETNCNT`, `GETZCNT`, `SETVAL`, `SETALL`, `_SEM_SEMUN_UNDEFINED. Important data structures and typedefs include struct semid_ds`, `struct ipc_perm sem_perm; /* operation permission struct */`, `struct semid_ds *buf; <= buffer for IPC_STAT & IPC_SET`, `struct seminfo *__buf; <= buffer for IPC_INFO`, `struct seminfo. The file directly includes or imports #include <sys/types.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <sys/types.h>`. It also depends on the `kvx` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `kvx` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is kvx`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
