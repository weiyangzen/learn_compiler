# Research: sources/yasm/modules/dbgfmts/dwarf2/dwarf2-aranges.c

## Purpose
`dwarf2-aranges.c` generates the `.debug_aranges` section for DWARF2 output, allowing consumers to map address ranges back to the generated compile unit.

## Important APIs/data structures
The public entry point is `yasm_dwarf2__generate_aranges(yasm_object *object, yasm_section *debug_info)`. The helper `dwarf2_append_arange()` writes an address/length pair using the target address size. `dwarf2_aranges_info` carries the destination section, object, and DWARF2 format state while traversing object sections.

## Control flow
Generation creates or retrieves `.debug_aranges` with alignment equal to twice the address size, emits a shared DWARF header via `yasm_dwarf2__add_head()`, aligns range entries to the tuple size, traverses all object sections, and emits a range for each section with attached DWARF2 section data. Each range starts at the first bytecode's symbol and has length computed from the first through last bytecode. The section ends with an all-zero range descriptor and updates the header end pointer.

## Dependencies
The file depends on Yasm expression, data-value, section traversal, bytecode distance, and symbol-table APIs. It depends on `dwarf2-dbgfmt.h` for shared state, section data callbacks, `yasm_dwarf2__append_bc()`, `yasm_dwarf2__bc_sym()`, and `dwarf2_head` handling.

## Integration points
`dwarf2-dbgfmt.c` calls this generator after it creates synthetic `.debug_info` for line information. The `.debug_aranges` header references `.debug_info`, and the section traversal only includes sections that line generation marked with `yasm_dwarf2__section_data_cb`.

## Risks
Ranges assume each section's relevant code is represented by first-to-last bytecode distance. Sparse sections, non-code data with DWARF section data, or bytecode ordering issues could overstate address coverage. Missing section data means no arange entry even if code exists.

## Test/build signals
The DWARF2 pass and generated-output tests exercise `.debug_aranges` emission indirectly when minimal debug info is generated. `dwarf32_testhd.asm` also contains explicit `.debug_aranges` content for pass-through behavior.
