# Research: sources/uclibc-ng/ldso/ldso/nds32/dl-startup.h

## Purpose
Defines NDS32 dynamic-loader entry assembly and bootstrap relocation handling.

## Important APIs and Data Structures
Defines `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `startup labels _start and _dl_start_user`, `COPY_UNALIGNED_WORD`, `GET_ARGV`, `and PERFORM_BOOTSTRAP_RELOC`.

## Control Flow
Startup assembly calls `_dl_start`, `then _dl_start_user adjusts skipped arguments and jumps to the program entry with _dl_fini available. Bootstrap relocation handles R_NDS32_NONE`, `R_NDS32_32`, `R_NDS32_GLOB_DAT`, `R_NDS32_JMP_SLOT`, `R_NDS32_32_RELA`, `and R_NDS32_RELATIVE`, using unaligned word copies where required.

## Dependencies
Depends on NDS32 assembly syntax, ELF relocation macros, `_dl_exit`, and generic startup code.

## Integration Points
Included by the generic loader startup path for NDS32 and paired with NDS32 sysdep and relocation interpreter files.

## Risks
Unaligned relocation writes are explicit and must match ABI requirements. Startup register setup and skipped-argument handling affect every dynamically linked program.

## Test and Build Signals
Build NDS32 ldso and run dynamic executables that require loader self-relocation and correct argv/env handoff.
