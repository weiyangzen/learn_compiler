# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/elf-fdpic.h

## Purpose

Declares Xtensa FDPIC ELF load-map structures and pointer relocation helper used by startup/linker code.

## Important APIs/Data Structures

Defines `struct elf32_fdpic_loadseg`, `struct elf32_fdpic_loadmap`, `struct elf32_fdpic_loadaddr`, and `__RELOC_POINTER`. The structures describe loaded PT_LOAD segments and runtime-vs-link-time address translations.

## Control Flow

`__RELOC_POINTER` finds the load segment containing a pointer VMA and translates it to the mapped runtime address. The structs are otherwise passive ABI records populated by the kernel or loader.

## Dependencies

Depends on `<elf.h>` and FDPIC ABI conventions where load maps arrive in startup registers.

## Integration Points

Integrated with `crt1.S`, `crtreloc.c`, dynamic loader interfaces, and FDPIC relocation paths.

## Risks

Load-map version/segment mismatches can relocate pointers to wrong addresses. Flexible array usage also depends on consumers allocating enough segment entries.

## Test/Build Signals

Signals are FDPIC builds and startup relocation tests for binaries with multiple PT_LOAD segments.
