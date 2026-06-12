# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/spr_defs.h

## Purpose
Defines OpenRISC special-purpose register group numbers, register offsets, bit masks, and helper constants used by low-level OR1K code that needs symbolic access to CPU control registers. The file is unusually broad for a header: it names SPR groups, system registers, supervision register bits, MMU/cache controls, performance counter fields, debug registers, and floating-point control/status bits.

## Important APIs/Data Structures
Detected preprocessor definitions: `MAX_GRPS`, `MAX_SPRS_PER_GRP_BITS`, `MAX_SPRS_PER_GRP`, `MAX_SPRS`, `SPRGROUP_SYS`, `SPRGROUP_DMMU`, `SPRGROUP_IMMU`, `SPRGROUP_DC`, `SPRGROUP_IC`, `SPRGROUP_MAC`, `SPRGROUP_D`, `SPRGROUP_PC`, `SPRGROUP_PM`, `SPRGROUP_PIC`, `SPRGROUP_TT`, `SPR_VR`, `SPR_UPR`, `SPR_CPUCFGR`, plus 239 more.

## Control Flow
Control flow is local to the implementation and follows architecture ABI rules encoded by adjacent headers.

## Dependencies
This file depends on adjacent architecture headers and the parent libc build. Within the restricted source set, the closest peer dependencies are files from the same `or1k` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Integrated through the architecture sysdeps build and adjacent headers.

## Risks
OR1K risks center on exact kernel/user ABI parity for register numbers, SPR bit definitions, and signal/core-file layouts; drift breaks debuggers and low-level context manipulation.

## Test/Build Signals
Build an or1k uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable.
