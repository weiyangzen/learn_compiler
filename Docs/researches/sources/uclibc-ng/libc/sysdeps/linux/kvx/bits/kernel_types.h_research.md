# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/kernel_types.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/kernel_types.h` maps libc-visible kernel ABI scalar typedefs such as inode, uid, gid, size, time, and offset types. The file has 44 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `__ASM_GENERIC_POSIX_TYPES_H. Important data structures and typedefs include typedef unsigned long __kernel_dev_t;`, `typedef unsigned long __kernel_ino_t;`, `typedef unsigned int __kernel_mode_t;`, `typedef unsigned int __kernel_nlink_t;`, `typedef long __kernel_off_t;`, `typedef int __kernel_pid_t;`, `typedef int __kernel_ipc_pid_t;`, `typedef unsigned int __kernel_uid_t;`, `typedef unsigned int __kernel_gid_t;`, `typedef unsigned long __kernel_size_t;`, `typedef long __kernel_ssize_t;`, `typedef long __kernel_ptrdiff_t;. The file directly includes or imports #include <asm/bitsperlong.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <asm/bitsperlong.h>`. It also depends on the `kvx` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `kvx` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is kvx`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
