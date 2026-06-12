# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/bits/ipc.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/bits/ipc.h` defines System V IPC flags, commands, keys, and the MetaG `ipc_perm` layout. The file has 54 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `IPC_CREAT`, `IPC_EXCL`, `IPC_NOWAIT`, `IPC_RMID`, `IPC_SET`, `IPC_STAT`, `IPC_PRIVATE. Important data structures and typedefs include struct ipc_perm. The file directly includes or imports #include <bits/types.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <bits/types.h>`. It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is metag`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
