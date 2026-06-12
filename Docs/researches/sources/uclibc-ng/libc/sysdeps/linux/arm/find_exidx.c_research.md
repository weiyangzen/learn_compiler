# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/find_exidx.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/find_exidx.c` implements the find exidx implementation for uClibc-ng on arm. It bridges the generic libc interface to target-specific Linux ABI or compiler runtime behavior.

## Important APIs/Data Structures

- Includes: `<link.h>`, `<unwind.h>`, `<bits/elf-fdpic.h>`.
- Declares data records including `elf32_fdpic_loadaddr`, `elf32_fdpic_loadmap`, `unw_eh_callback_data`, `dl_phdr_info`.
- Implements functions `__dl_addr_in_loadaddr`, `find_exidx_callback`, `__gnu_Unwind_Find_exidx`.

## Control Flow

`__gnu_Unwind_Find_exidx()` initializes callback state and calls `dl_iterate_phdr()`. The callback checks whether the program counter belongs to a loaded object, locates any `PT_ARM_EXIDX` program header, records the exception-index table address and length, then the public entry returns the table start and entry count.

## Dependencies

This file depends on preprocessor includes `<link.h>`, `<unwind.h>`, `<bits/elf-fdpic.h>`.

## Integration Points

The source is compiled into the arm sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- The implementation sits on an ABI boundary, so small signature, errno, aliasing, or structure-conversion mistakes can become user-visible libc regressions.
- Exception-index discovery depends on program-header interpretation and FDPIC relocation rules.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Runtime smoke tests should exercise success and failure paths through the public libc entry point and check errno, aliases, and ABI-visible side effects.
