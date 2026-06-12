# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/bits/elf-dsbt.h

## Purpose
Defines c6x private libc `<bits/...>` ABI constants, types, or inline helpers for `elf-dsbt`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
C entry points or helpers: `__reloc_pointer. Data structures: elf32_dsbt_loadseg`, `elf32_dsbt_loadmap`, `elf32_dsbt_loadaddr. Key macros/constants: _BITS_ELF_DSBT_H`, `__RELOC_POINTER`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `elf.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
