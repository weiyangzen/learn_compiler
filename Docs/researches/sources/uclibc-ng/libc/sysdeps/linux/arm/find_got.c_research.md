# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/find_got.c

## Purpose
Implements ARM FDPIC unwinder support for locating the GOT associated with a program counter by walking loaded shared-object metadata.

## Important APIs / Data Structures
C entry points or helpers: `__dl_addr_in_loadaddr`, `find_got_callback`, `__gnu_Unwind_Find_got. Data structures: got_callback_data`, `elf32_fdpic_loadmap`.

## Control Flow
`__gnu_Unwind_Find_got` seeds a callback record with the control-block address, iterates load maps with `dl_iterate_phdr`, and the callback selects the matching FDPIC load address whose segment range covers the target PC.

## Dependencies
Includes: `link.h`, `unwind.h`, `bits/elf-fdpic.h`.

## Integration Points
Exports or defines `__dl_addr_in_loadaddr`, `find_got_callback`, `__gnu_Unwind_Find_got` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the arm port.

## Risks
Main risk is architecture drift: compiler, kernel, or loader ABI changes can invalidate assumptions that are not checked on non-target hosts.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. No source-local test harness is present in the listed file.
