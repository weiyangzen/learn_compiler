# Research: sources/yasm/modules/dbgfmts/dwarf2/dwarf2-line.c

## Purpose
`dwarf2-line.c` parses `.file` and `.loc` directives and generates the DWARF line number program in `.debug_line`.

## Important APIs/data structures
The public entry points are `yasm_dwarf2__generate_line()`, `yasm_dwarf2__dir_loc()`, and `yasm_dwarf2__dir_file()`. Important internal types include `dwarf2_line_state` for DWARF line-machine registers, `dwarf2_line_op` for standard and extended line op bytecode, `dwarf2_spp` for statement-program prologue spans, and `dwarf2_line_info` for section traversal state.

Opcode constants define DWARF standard line operations, DWARF3 extensions when `WITH_DWARF3` is enabled, extended operations such as `DW_LNE_set_address`, and special-opcode encoding parameters.

## Control flow
`.file` either sets the object source filename for a bare string or adds an indexed file table entry. `.loc` validates required file and line constants, optional column, and qualifiers such as `is_stmt`, `isa`, `discriminator`, `basic_block`, `prologue_end`, and `epilogue_begin`, then appends a `dwarf2_loc` to the current section.

Line generation optionally derives file tables from the source line map, writes the DWARF header and statement-program prologue, traverses object sections, and emits one sequence per line-bearing section. For assembly-source-generated line info it walks bytecodes and maps virtual lines through `yasm_linemap`; for explicit `.loc` data it resolves each location to following bytecode and preceding symbol. It chooses special opcodes, `advance_line`, `advance_pc`, `const_add_pc`, and extended address/end-sequence opcodes based on address and line deltas.

## Dependencies
The file depends heavily on Yasm's line map, sections, bytecodes, expressions, integer/LEB128 helpers, warnings/errors, and directive valparam parsing. It relies on shared DWARF2 state and section-data callbacks from `dwarf2-dbgfmt.h`.

## Integration points
`dwarf2-dbgfmt.c` registers `.file` and `.loc` directives to these parsers and calls line generation before info/aranges generation. Sections receiving `dwarf2_section_data` also drive `.debug_aranges`.

## Risks
Location finalization assumes source order matches section order and warns that future subsection support would break this. The `is_stmt` assignment appears inverted relative to names (`0` sets, `1` clears), so behavior must be preserved or fixed with tests. Missing filename entries cause internal errors or user errors depending on path. Precomputed bytecode lengths make later recalculation invalid.

## Test/build signals
`dwarf32-err.asm` exercises directive validation. `dwarf64_2loc.asm` checks multiple `.loc` directives at the same address. `dwarf64_pathname.asm` checks source pathname handling through line-map generation. `dwarf32_testhd.asm` exercises GAS-style pass-through with explicit debug sections.
