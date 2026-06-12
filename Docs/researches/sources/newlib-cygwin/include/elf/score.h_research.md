# Research: sources/newlib-cygwin/include/elf/score.h

## Purpose
Defines Score ELF instruction marker constants, machine and PIC flags, special section indices, section flags, dynamic tags, and relocation numbers.

## Important APIs/Data Structures
Exports opcode parity masks and instruction-width markers, `GP_DISP_LABEL`, `EF_SCORE_MACH`, `EF_SCORE_PIC`, `EF_SCORE_FIXDEP`, Score machine values, special section indices for text/data/scommon, Score section flags for GP-relative, merge, address, string, no-strip, local, generated names, and no-duplicate semantics, dynamic tags for GOT and symbol-table metadata, and `elf_score_reloc_type`.

## Control Flow
No runtime flow exists. Constants encode linker and simulator expectations.

## Dependencies
Includes `elf/reloc-macros.h` and common ELF reserved section constants.

## Integration Points
Score assembler, linker, dynamic metadata handling, PIC setup via `_gp_disp`, section flag processing, and readelf relocation display integrate with this header.

## Risks
Several section flags overlap high bits and carry linker policy. Incorrect preservation can affect stripping, merging, local-thread handling, and duplicate section removal. Machine/PIC flags must be merged carefully.

## Test/Build Signals
Signals include Score target builds, relocation decoding, PIC `_gp_disp` tests, section flag preservation tests, dynamic tag parsing, and machine compatibility tests.
