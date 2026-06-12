# Research: sources/uclibc-ng/ldso/ldso/i386/dl-startup.h

## Purpose
Defines i386 `_start` assembly and bootstrap relocation handling for the dynamic linker.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `and inline PERFORM_BOOTSTRAP_RELOC. Uses _dl_start`, `_dl_skip_args`, `_dl_fini`, `GOT-relative addressing`, `and relocations R_386_32`, `R_386_PC32`, `R_386_GLOB_DAT`, `R_386_JMP_SLOT`, `and R_386_RELATIVE`.

## Control Flow
Startup calls `_dl_start`, saves the returned user entry in `%edi`, computes the GOT in `%ebx`, adjusts the initial stack by `_dl_skip_args`, places `_dl_fini` in `%edx` per i386 ELF ABI, and jumps to the user entry. Bootstrap relocation patches the loader's own early relocations.

## Dependencies
Depends on i386 ELF ABI stack layout and GOT conventions.

## Integration Points
Included by `dl-startup.c` to specialize the common bootstrap and final application transfer.

## Risks
Stack adjustment assumes `_dl_skip_args` is sane relative to `argc`. Unsupported bootstrap relocation types abort.

## Test/Build Signals
Runtime validation includes normal interpreter startup and standalone ldso invocation that skips loader-consumed arguments correctly.
