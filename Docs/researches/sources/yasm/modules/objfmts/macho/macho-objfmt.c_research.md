# Research: sources/yasm/modules/objfmts/macho/macho-objfmt.c

## Purpose
Implements Yasm Mach-O object output for generic Mach-O selection plus explicit 32-bit and 64-bit Mach-O modules. It owns Mach-O header constants, section metadata, relocation encoding, symbol/string-table emission, section switching, and the `.build_version` directive used by Mach-O tests.

## Important APIs/Data Structures
Exports `yasm_macho_LTX_objfmt`, `yasm_macho32_LTX_objfmt`, and `yasm_macho64_LTX_objfmt`. Core structures are `macho_reloc`, `macho_section_data`, `macho_symrec_data`, `yasm_objfmt_macho`, and `macho_objfmt_output_info`; core callbacks include create/output/destroy/default-section/init-section/section-switch/special-symbol handlers.

## Control Flow
Creation verifies the x86 architecture and selects 32-bit or amd64 behavior, defining `..gotpcrel` for 64-bit. Output resolves values through `macho_objfmt_output_value`, collects section sizes, writes section contents and relocations, emits Mach-O segment/symtab/build-version load commands, then walks symbols to write nlist and string table records.

## Dependencies
Depends on `util.h`, `libyasm.h`, Yasm object/section/symbol/bytecode traversal APIs, expression simplification, integer helpers, directive helpers, and endian write macros. It encodes Mach-O ABI constants internally rather than including platform Mach-O headers.

## Integration Points
Registered as object-format plugins with keywords `macho`, `macho32`, and `macho64`. Parser integration comes through section directives, special symbols such as `..gotpcrel`, symbol visibility/type metadata, and the Mach-O-specific build-version directive.

## Risks
The source itself documents limitations around BSS ordering, symbol-relative relocation, 64-bit absolute addressing, alignment behavior, and cross-section symbol differences. Relocation classification is architecture-sensitive, so small expression-handling changes can silently alter link-time behavior.

## Test/Build Signals
Covered by the listed Mach-O CMake/Makefile entries and NASM/GAS Mach-O fixture scripts in this work item. Important build signals are successful compilation of this module and byte-for-byte `.hex` comparisons from `macho32_test.sh`, `macho64_test.sh`, `gas_macho32_test.sh`, and `gas_macho64_test.sh`.
