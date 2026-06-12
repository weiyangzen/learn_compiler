# Research: sources/yasm/modules/dbgfmts/dwarf2/dwarf2-dbgfmt.c

## Purpose
`dwarf2-dbgfmt.c` is the DWARF2 debug-format module root. It allocates module state, registers `.file`/`.loc` directives, coordinates line/info/aranges generation, and provides shared bytecode and section-data helpers.

## Important APIs/data structures
The module exports `yasm_dwarf2_LTX_dbgfmt`. Shared helpers include `yasm_dwarf2__append_bc()`, `yasm_dwarf2__bc_sym()`, `yasm_dwarf2__add_head()`, and `yasm_dwarf2__set_head_end()`. Internal `struct dwarf2_head` tracks the bytecode span used to compute DWARF unit lengths and optional references to related debug sections.

`yasm_dbgfmt_dwarf2` from the header stores directory and file tables, DWARF format width, address size, offset size, and minimum instruction length.

## Control flow
`dwarf2_dbgfmt_create()` initializes dynamic tables, defaults to 32-bit DWARF format, derives target address size, and records architecture minimum instruction length. `dwarf2_dbgfmt_generate()` first generates `.debug_line`; if line data exists and `.debug_info` is missing or effectively empty, it creates minimal `.debug_info`, `.debug_abbrev`, and `.debug_aranges`. Destruction releases directory and filename storage.

The head bytecode writes the DWARF initial length, version, optional debug-section pointer, address size, and segment size. Its length is precomputed at creation; calling its calc-len hook is an internal error.

## Dependencies
The file depends on Yasm core object, section, bytecode, symbol, directive, architecture, and output-relocation APIs. It depends on sibling DWARF2 files through declarations in `dwarf2-dbgfmt.h`.

## Integration points
This is the module registration point consumed by Yasm's debug-format loader. It connects parser directives to `dwarf2-line.c`, generation to `dwarf2-info.c` and `dwarf2-aranges.c`, and shared section data cleanup to all sections that receive `.loc` data.

## Risks
DWARF64 support is structurally present but creation currently defaults to `DWARF2_FORMAT_32BIT`. Header length calculation is sensitive to bytecode start/end pointers. Synthetic `.debug_info` is skipped when a user-provided debug info section is non-empty, so mixed manual/generated debug sections need careful handling.

## Test/build signals
Build signals come from both CMake and automake source lists. Runtime signals are the DWARF2 test scripts, especially pass-through tests that provide their own debug sections and generated tests that rely on synthetic line/info/aranges output.
