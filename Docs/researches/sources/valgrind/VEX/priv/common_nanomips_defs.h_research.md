# Research: sources/valgrind/VEX/priv/common_nanomips_defs.h

## Purpose
`common_nanomips_defs.h` defines shared nanoMIPS opcode and sub-opcode enumerations for VEX nanoMIPS guest/host code. It is a compact instruction-decoding vocabulary used by nanoMIPS translators and selectors.

## Important APIs/Data Structures
- Include guard `__VEX_COMMON_NANOMIPS_DEFS_H`.
- `nanoMIPSopcodes` maps primary 6-bit opcode values such as `P_ADDIURI`, `LW16`, `P32A`, `P48I`, `PLSU12`, `PBR1`, `SW16`, `P_LUI`, and `MOVEPREV`.
- Secondary enum groups model instruction pools and fields: `nanoP48I`, `nano_PJ`, `nanoPLSS9`, `nanoPU12`, `nanoP16RI`, `nanoPRI`, `nano_P32A`, `nano_POOL32A0`, `nano_POOL32A7`, `nano_POOL32Axf4`, `nano_PLSX`, `nano_PPLSX`, `nano_PPLSXS`, `nano_PLSU12`, `nano_PSHIFT`, `nano_PLSS0`, `nano_PGPBH`, `nano_PLSS1`, `nano_LL`, `nano_SC`, `nano_PBR1`, `nano_PBR2`, `nano_PBRI`, `nano_PGPW`, `nano_POOL32Axf`, and `nano_POOL16C_00`.
- Enumerators encode exact opcode bit patterns for loads/stores, branches, arithmetic/logical instructions, shifts, traps/syscalls, coprocessor operations, and global-pointer-relative forms.

## Control Flow
The header has no functions or runtime flow. It provides compile-time enum constants for switch statements and bitfield decoders elsewhere in VEX.

## Dependencies
There are no included headers. Consumers must provide integer extraction logic and use these enum names consistently with nanoMIPS instruction encodings.

## Integration Points
`VEX/Makefile.am` lists this file as a private header. It is intended for `guest_nanomips_*` and `host_nanomips_*` implementation files that decode, translate, or select nanoMIPS instructions.

## Risks
- Opcode constants are specification-sensitive; a wrong numeric value can misdecode instructions without compiler warnings.
- Naming varies in style and capitalization, including leading underscores and mixed `0X`/`0x`, so new code must avoid near-duplicate or typo-prone identifiers.
- Because enums are grouped by instruction pools, consumers must select the correct pool before comparing secondary values.
- No static assertions tie these values to an external spec.

## Test/Build Signals
Build signal is successful compilation of nanoMIPS guest and host VEX files. Behavioral signals require nanoMIPS decoder tests, translation tests for each opcode pool, branch/load/store coverage, and Valgrind execution on nanoMIPS binaries where supported.
