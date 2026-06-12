# Research: sources/uclibc-ng/ldso/ldso/aarch64/dl-startup.h

## Purpose
Provides AArch64 dynamic-loader entry assembly and bootstrap relocation handling.

## Important APIs/Data Structures
Defines `_start`, `_dl_start_user`, `GET_ARGV`, `and PERFORM_BOOTSTRAP_RELOC. The relocation helper handles R_AARCH64_NONE`, `R_AARCH64_ABS64`, `R_AARCH64_GLOB_DAT`, `and R_AARCH64_JUMP_SLOT`.

## Control Flow
Startup passes the initial stack pointer to `_dl_start`, `saves the returned user entry point`, `optionally adjusts argc`, `argv`, `envp`, `and auxv using _dl_skip_args`, `computes envp`, `loads _dl_fini`, and branches to the user entry. Bootstrap relocation writes symbol plus addend for supported relocation types and exits on anything else.

## Dependencies
Depends on `_dl_start`, `_dl_skip_args`, `_dl_fini`, `ELF relocation macros`, `and _dl_exit. It includes features.h`.

## Integration Points
Included by generic `dl-startup.c` for AArch64. It establishes the ABI handoff from kernel to loader and loader to program.

## Risks
Stack adjustment must preserve auxv layout exactly when ldso is invoked as a command. Unsupported bootstrap relocation types cause immediate process exit.

## Test/Build Signals
AArch64 dynamic executable startup is the main signal. Tests should include normal interpreter startup and invoking the loader directly with an executable argument.
