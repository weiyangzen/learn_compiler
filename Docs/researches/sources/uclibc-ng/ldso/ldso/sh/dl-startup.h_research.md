# Research: sources/uclibc-ng/ldso/ldso/sh/dl-startup.h

## Purpose
Defines SuperH dynamic-loader startup support and bootstrap relocation behavior.

## Important APIs and Data Structures
Defines `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `and PERFORM_BOOTSTRAP_RELOC`. The macro operates on relocation entries, relocation addresses, symbol values, load address, and symbol table information.

## Control Flow
Startup enters the generic loader and later transfers to user code. Bootstrap relocation handles `R_SH_REL32`, `R_SH_DIR32`, `R_SH_GLOB_DAT`, `R_SH_JMP_SLOT`, `R_SH_RELATIVE`, `and R_SH_NONE`, exiting on unsupported relocations.

## Dependencies
Depends on SH assembly/startup conventions, ELF relocation constants, and `_dl_exit`.

## Integration Points
Included by generic `dl-startup.c` for SH builds and paired with SH sysdep helpers for GOT and load-address handling.

## Risks
Relative relocation arithmetic must match SH ABI expectations. Unsupported bootstrap relocations fail before full loader diagnostics are available.

## Test and Build Signals
Build SH ldso and run a dynamically linked executable. Confirm loader self-relocation, argv recovery, and application entry.
