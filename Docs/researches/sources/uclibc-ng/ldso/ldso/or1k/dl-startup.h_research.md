# Research: sources/uclibc-ng/ldso/ldso/or1k/dl-startup.h

## Purpose
Defines OpenRISC/or1k dynamic-loader entry assembly and bootstrap relocation behavior.

## Important APIs and Data Structures
Defines `_start`, `_dl_start_user`, `GET_ARGV`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `and PERFORM_BOOTSTRAP_RELOC`.

## Control Flow
Startup assembly computes loader addressing state, calls `_dl_start`, and later jumps to the user entry. Bootstrap relocation handles `R_OR1K_RELATIVE` and exits for unsupported types.

## Dependencies
Depends on or1k assembly syntax, ELF relocation macros, `_dl_exit`, and generic startup code.

## Integration Points
Included by generic startup for or1k and paired with or1k sysdep GOT/load-address helpers.

## Risks
Incorrect branch delay or register setup can break early startup. The narrow bootstrap relocation set must match linker output for ldso.

## Test and Build Signals
Build or1k ldso and run a dynamic program. Confirm loader self-relocation, argv setup, and user-code entry.
