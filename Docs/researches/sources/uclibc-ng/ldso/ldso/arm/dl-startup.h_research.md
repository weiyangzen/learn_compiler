# Research: sources/uclibc-ng/ldso/ldso/arm/dl-startup.h

## Purpose
Provides ARM and ARM FDPIC loader entry assembly plus bootstrap relocation handling.

## Important APIs/Data Structures
Defines `_start/__dl_thumb_start assembly variants`, `GET_ARGV`, `PERFORM_BOOTSTRAP_RELOC`, `optional FDPIC DL_START and START`, `a fallback raise for FDPIC`, `and DL_UPDATE_LOADADDR_HDR`.

## Control Flow
Non-FDPIC startup passes the stack pointer to `_dl_start`, gets the user entry point, adjusts `argc`/`argv` using `_dl_skip_args`, computes `envp`, loads `_dl_fini`, and branches via ARM/Thumb interworking. FDPIC startup self-relocates `.rofixup`, calls `_dl_start` with load maps, and returns a function descriptor for the program entry.

## Dependencies
Depends on `features.h`, `bits/arm_bx.h`, `ARM/Thumb ISA macros`, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `__self_reloc`, `FDPIC load-map types`, `and _dl_exit`.

## Integration Points
Included by generic loader startup for ARM. It ties kernel entry state to generic loader initialization and defines bootstrap relocation semantics for ARM relocation types.

## Risks
ARM/Thumb interworking and stack alignment are fragile. FDPIC startup requires correct GOT and load-map preservation. `R_ARM_PC24` bootstrap relocation can fail if out of range.

## Test/Build Signals
ARM tests should cover ARM mode, Thumb mode, direct loader invocation, and FDPIC where configured. Startup failures usually indicate bad stack/GOT/bootstrap relocation handling.
