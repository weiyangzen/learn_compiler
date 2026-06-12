# Research: sources/newlib-cygwin/include/elf/tic6x.h

## Purpose
Defines TI C6X ELF relocations, section/program/dynamic tags, special section index, program header attributes, object attribute enums, ISA attribute values, and unwind section names.

## Important APIs/Data Structures
Exports `elf_tic6x_reloc_type`, including absolute, PC-relative, low/high halves, DSBT, GOT, PLT, copy, jump-slot, relative, and TLS relocations. Defines `EF_C6000_REL`, C6000 and TI section types, `SHN_TIC6X_SCOMMON`, `PT_C6000_PHATTR`, DSBT/preempt-map dynamic tags, `PHA_NULL`, `PHA_BOUND`, and `PHA_READONLY`. It includes `tic6x-attrs.h` under a `TAG` macro to build attribute enum values, defines `C6XABI_Tag_ISA_*` ISA values, and exports unwind section-name strings.

## Control Flow
No runtime flow exists. Preprocessor include-fragment expansion creates the attribute enum.

## Dependencies
Includes `elf/reloc-macros.h` and `elf/tic6x-attrs.h`.

## Integration Points
TI C6X assembler, linker, DSBT and preemption-map support, object attribute parsing, unwind table handling, dynamic loader metadata, and readelf display use this header.

## Risks
Attribute enum generation depends on `tic6x-attrs.h` and the local `TAG` macro discipline. DSBT dynamic tags and special section types sit in processor-specific ranges and must not collide with generic tags.

## Test/Build Signals
Signals include TIC6X target builds, relocation-name decoding, DSBT dynamic tag tests, object attribute parsing, unwind section recognition, and TLS relocation tests.
