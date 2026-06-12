# Research: sources/newlib-cygwin/include/elf/cr16c.h

## Purpose
`elf/cr16c.h` defines CompactRISC CR16C ELF relocation indexes plus encoded CR16C relocation opcodes and a mapping structure between them.

## Important APIs/Data Structures
The relocation enum `elf_cr16c_reloc_type` provides compact indexes such as `RINDEX_16C_*` and `RINDEX_16C_MAX`. The `R_16C_*` macros define encoded relocation descriptors for numeric, displacement, register, absolute, and immediate fields with checked `_C` variants. `typedef struct reloc_map` maps BFD relocation indexes to CR16C relocation IDs.

## Control Flow
No functions are defined. Target code uses enum indexes internally and uses `reloc_map` data to translate to and from external CR16C relocation encodings.

## Dependencies
It includes `elf/reloc-macros.h` and depends on BFD relocation tables that instantiate and use `reloc_map`.

## Integration Points
It integrates assembler relocation emission, object-file relocation parsing, linker application, and checked versus unchecked relocation behavior.

## Risks
There are two related numeric domains: enum indexes and encoded `R_16C_*` values. Mixing them will create relocation records that look valid but map to wrong fields or checks.

## Test/Build Signals
Good signals include CR16C target builds, map-table round trips for all `RINDEX_16C_*` values, checked/unchecked overflow tests, and relocation fixture links for displacement/register/immediate encodings.
