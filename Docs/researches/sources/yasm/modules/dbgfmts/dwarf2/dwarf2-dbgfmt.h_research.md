# Research: sources/yasm/modules/dbgfmts/dwarf2/dwarf2-dbgfmt.h

## Purpose
`dwarf2-dbgfmt.h` is the shared private interface for Yasm's DWARF2 debug-format implementation.

## Important APIs/data structures
The header defines `WITH_DWARF3`, enabling DWARF3 line-program extensions in the implementation. `dwarf2_filename` stores full path, basename, and directory-table index. `yasm_dbgfmt_dwarf2` stores module base data, directory and filename arrays, format width, address size, offset size, and architecture minimum instruction length.

`dwarf2_loc` records parsed `.loc` directive data, including file, line, column, discriminator, ISA, statement flags, block/prologue/epilogue flags, and resolved bytecode/symbol anchors. `dwarf2_section_data` attaches a queue of locations to a Yasm section.

## Control flow
The header does not implement control flow, but its declarations define the generator sequence: line generation, optional aranges generation, optional pubnames generation, and minimal info generation. It also exposes helpers for appending bytecode, resolving bytecode symbols, and managing DWARF header bytecode spans.

## Dependencies
It depends on Yasm core types such as `yasm_dbgfmt_base`, `yasm_section`, `yasm_bytecode`, `yasm_object`, `yasm_linemap`, `yasm_errwarns`, `yasm_valparamhead`, and `yasm_assoc_data_callback`.

## Integration points
All DWARF2 implementation files include this header. Parser directives call `yasm_dwarf2__dir_file()` and `yasm_dwarf2__dir_loc()`, while module generation calls the line, info, and aranges entry points declared here.

## Risks
The shared structs encode ownership expectations using comments rather than compiler-enforced rules. File and directory arrays are manually resized and freed. `WITH_DWARF3` changes emitted line opcodes and operand tables, so consumers expecting strict DWARF2-only line programs should be considered.

## Test/build signals
Any compile of the DWARF2 module validates this header's declarations against the C files. The `.loc` and `.file` tests validate the fields in `dwarf2_loc` and filename tables indirectly.
