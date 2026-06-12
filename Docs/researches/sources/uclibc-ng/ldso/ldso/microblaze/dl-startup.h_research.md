# Research: sources/uclibc-ng/ldso/ldso/microblaze/dl-startup.h

## Purpose
Defines MicroBlaze dynamic-loader entry assembly and bootstrap relocation behavior.

## Important APIs and Data Structures
Important definitions are `_start`, `_dl_start_user`, `GET_ARGV`, `and PERFORM_BOOTSTRAP_RELOC`. The relocation macro consumes loader relocation entries, relocation addresses, symbol values, and the loader load base.

## Control Flow
The `_start` assembly computes the runtime base, calls `_dl_start`, and branches to `_dl_start_user`. The user handoff adjusts skipped arguments and jumps to the program entry. Bootstrap relocation handles `R_MICROBLAZE_REL` and `R_MICROBLAZE_NONE`, exiting on unsupported relocation types.

## Dependencies
Depends on MicroBlaze assembly syntax, the generic `dl-startup.c contract`, `ELF_R_TYPE`, `MicroBlaze relocation constants`, `and _dl_exit`.

## Integration Points
Included for MicroBlaze ldso builds to connect kernel entry state to the C dynamic loader and to make loader self-relocation possible.

## Risks
Incorrect base computation or stack handoff breaks startup before full diagnostics are available. Limited bootstrap relocation coverage assumes the loader only emits supported relocations.

## Test and Build Signals
Build a MicroBlaze dynamic loader and run a dynamically linked executable. Startup should prove `_dl_start` entry, self-relocation, argv recovery, and final jump to user code.
