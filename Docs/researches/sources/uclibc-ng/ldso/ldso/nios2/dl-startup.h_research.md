# Research: sources/uclibc-ng/ldso/ldso/nios2/dl-startup.h

## Purpose
Defines Nios II dynamic-loader startup and bootstrap relocation support.

## Important APIs and Data Structures
Defines `LDSO_NEED_DPNT`, `_dl_nios2_get_gp_value`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `and PERFORM_BOOTSTRAP_RELOC`.

## Control Flow
Startup code obtains the GP value, calls `_dl_start`, and transfers to the user program through the loader handoff path. Bootstrap relocation handles `R_NIOS2_RELATIVE` and exits for unsupported relocation types.

## Dependencies
Depends on Nios II assembly conventions, dynamic-table access, relocation constants, `_dl_exit`, and generic `dl-startup.c`.

## Integration Points
Included by the generic startup implementation for Nios II builds and paired with Nios II GP helper logic.

## Risks
GP setup is essential for GOT access. The bootstrap relocator is intentionally narrow, so the linker must not emit unsupported relocations for the loader bootstrap set.

## Test and Build Signals
Build Nios II ldso and run a dynamically linked program. Confirm loader self-relocation, GP-based global access, and application entry.
