# Research: sources/uclibc-ng/ldso/ldso/csky/dl-startup.h

## Purpose
Defines C-SKY startup assembly and bootstrap relocations for the dynamic loader.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `and PERFORM_BOOTSTRAP_RELOC. Handles ABI v1/v2 startup differences and relocations R_CKCORE_RELATIVE`, `R_CKCORE_GLOB_DAT`, `R_CKCORE_JUMP_SLOT`, `R_CKCORE_ADDR32`, `and R_CKCORE_NONE`.

## Control Flow
The startup stub passes the initial stack pointer to `_dl_start`, reloads the GOT, adjusts `argc` and the stack by `_dl_skip_args`, computes `_dl_fini`, and jumps to the user entry. Bootstrap relocation patches the loader's own essential relocations before normal calls are permitted.

## Dependencies
Depends on C-SKY registers (`sp`, `gb`, `a0`, `r0`, `etc.)`, `ABI version macros`, `_dl_skip_args`, `_dl_fini`, and C-SKY relocation constants.

## Integration Points
Included by the common startup implementation and controls the handoff from kernel entry to generic loader startup.

## Risks
Inline comments flag potential bugs when `_dl_skip_args > argc` and possible stack alignment issues after adjustment. Unsupported bootstrap relocation types abort.

## Test/Build Signals
Build should cover both `__CSKYABIV1__` and `__CSKYABIV2__` configurations. Runtime validation includes standalone ldso invocation with skipped arguments and normal interpreter startup.
