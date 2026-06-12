# Research: sources/newlib-cygwin/include/elf/xtensa.h

## Purpose
Defines Xtensa ELF ABI constants: relocation numbers, processor flags, dynamic tags, and property-table layout. It is used by binutils to preserve Xtensa-specific code transformation metadata.

## Important APIs/Data Structures
`elf_xtensa_reloc_type` covers static, dynamic, PLT, operand-slot, assembler expand/simplify, difference, TLS, and GNU vtable relocations. Flags include `EF_XTENSA_MACH`, `EF_XTENSA_XT_INSN`, and `EF_XTENSA_XT_LIT`. Dynamic tags describe GOT location tables. `property_table_entry` stores `address`, `size`, and `flags`; macros encode literal/instruction/data/unreachable status, branch target alignment, block alignment, no-density/reorder/transform markers, and absolute-literal markers.

## Control Flow
No local runtime flow exists. Consumers parse property tables and switch on relocation numbers to drive linker relaxation, instruction transformation, and dynamic relocation handling.

## Dependencies
Depends on `elf/reloc-macros.h` and BFD scalar types `bfd_vma` and `flagword`.

## Integration Points
Used by Xtensa assembler property emission, BFD relocation handling, linker relaxation/optimization, GOT table processing, and object inspection tools.

## Risks
Property-table flags control code transformations; losing or mis-setting them can make the linker rewrite unsafe instruction regions. Setter macros evaluate arguments directly, so callers must avoid side-effect-heavy expressions.

## Test/Build Signals
Signals include Xtensa binutils builds, relocation and TLS tests, linker relaxation tests honoring `.xt.insn`, `.xt.lit`, `.xt.prop`, and readelf/objdump validation of property sections and dynamic tags.
