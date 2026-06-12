# Research: sources/uclibc-ng/libc/sysdeps/linux/m68k/bits/kernel_stat.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/m68k/bits/kernel_stat.h` defines kernel-facing stat buffer layouts used by syscall wrappers before conversion to public stat structures. The file has 52 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `_BITS_STAT_STRUCT_H`, `_HAVE_STAT64___ST_INO. Important data structures and typedefs include struct kernel_stat {`, `struct timespec st_atim;`, `struct timespec st_mtim;`, `struct timespec st_ctim;`, `struct kernel_stat64 {`, `struct timespec st_atim;`, `struct timespec st_mtim;`, `struct timespec st_ctim;`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

It also depends on the `m68k` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `m68k` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is m68k`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `m68k` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
