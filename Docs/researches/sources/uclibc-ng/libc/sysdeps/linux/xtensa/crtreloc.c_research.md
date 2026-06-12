# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/crtreloc.c

## Purpose

Performs early relocation support for Xtensa FDPIC/static startup code before normal libc initialization is available.

## Important APIs/Data Structures

Uses `struct elf32_fdpic_loadmap` data from `<link.h>` and relocation-list symbols passed by `crt1.S`. The important helper is `__self_reloc`, which adjusts read-only fixup entries using executable and interpreter load maps.

## Control Flow

Startup passes load-map and fixup-list bounds into the relocation helper. The code walks relocation/fixup entries and rewrites addresses so position-independent startup can call later libc functions safely.

## Dependencies

Depends on `<sys/types.h>`, `<link.h>`, FDPIC ABI data structures, and linker-provided fixup lists.

## Integration Points

Integrated with `crt1.S` FDPIC path and static PIE relocation before `__uClibc_main`.

## Risks

Early relocation code runs before usual runtime safety nets; malformed bounds or load maps can break every subsequent call target.

## Test/Build Signals

Signals are successful FDPIC/static PIE linking and running a minimal relocated Xtensa program through startup.
