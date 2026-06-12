# Research: sources/newlib-cygwin/include/elf/cris.h

## Purpose
`elf/cris.h` defines Axis CRIS ELF relocation numbers and e_flags used to describe underscore naming and CRIS architecture variants.

## Important APIs/Data Structures
The relocation enum `elf_cris_reloc_type` includes normal absolute/PC-relative relocations, GOT/PLT/GOTOFF/GOTPC forms, copy/jump-slot/relative dynamic relocations, TLS forms, size relocations, and GNU vtable relocations. Flags include `EF_CRIS_UNDERSCORE`, `EF_CRIS_VARIANT_MASK`, `EF_CRIS_VARIANT_ANY_V0_V10`, `EF_CRIS_VARIANT_V32`, and `EF_CRIS_VARIANT_COMMON_V10_V32`.

## Control Flow
There is no runtime code. Linker and object-reader code switch on relocation enum values and inspect `e_flags` to enforce variant compatibility and naming conventions.

## Dependencies
It includes `elf/reloc-macros.h` and depends on common ELF dynamic relocation semantics.

## Integration Points
The header integrates CRIS assembler/linker relocation handling, dynamic linking, TLS support, and target variant compatibility checks.

## Risks
Variant flags determine whether code is valid for v0-v10, v32, or common subsets. Incorrect merging can link mutually incompatible objects. Underscore naming affects external symbol ABI compatibility.

## Test/Build Signals
Signals include CRIS target builds, variant flag merge tests, underscore symbol ABI tests, dynamic relocation fixtures, and TLS relocation coverage.
