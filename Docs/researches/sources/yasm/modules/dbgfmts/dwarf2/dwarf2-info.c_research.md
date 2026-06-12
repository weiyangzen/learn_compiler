# Research: sources/yasm/modules/dbgfmts/dwarf2/dwarf2-info.c

## Purpose
`dwarf2-info.c` generates minimal `.debug_info` and `.debug_abbrev` sections needed to make Yasm-generated `.debug_line` useful to DWARF consumers.

## Important APIs/data structures
The public entry point is `yasm_dwarf2__generate_info(yasm_object *object, yasm_section *debug_line, yasm_section *main_code)`. The file defines DWARF tag, form, and attribute enums used by the generated compile-unit DIE. `dwarf2_abbrev_attr` and `dwarf2_abbrev` model abbreviation records with a tail queue of attributes. `dwarf2_abbrev_bc_callback` serializes abbreviation bytecode.

## Control flow
Generation creates `.debug_abbrev` and `.debug_info`, clears their alignment, creates abbreviation id 1 for a `DW_TAG_compile_unit`, and emits a DWARF info header that points at `.debug_abbrev`. It writes abbreviation id 1 to `.debug_info`, then appends matching abbreviation attributes while emitting actual DIE values: `DW_AT_stmt_list`, optional `DW_AT_low_pc` and `DW_AT_high_pc` if one contiguous code section exists, source filename, current working directory, producer string, and assembler language. It appends a terminating abbreviation id 0 and marks the info header end.

## Dependencies
The file depends on Yasm data-value, expression, section, bytecode, symbol, architecture, current-directory, environment, and LEB128 APIs. It relies on `dwarf2-dbgfmt.h` for shared state and header helpers.

## Integration points
`dwarf2-dbgfmt.c` calls this generator only when line sections exist and no meaningful `.debug_info` was supplied by the input. `.debug_aranges` later references the generated `.debug_info`. The producer string is normalized to `yasm HEAD` under `YASM_TEST_SUITE` for stable expected outputs.

## Risks
The generated debug info is intentionally minimal and assumes all code is contiguous only when line generation reports exactly one line-bearing section. The assembler language uses `DW_LANG_Mips_Assembler` as a substitute, which may surprise consumers. Lengths are precomputed and calc-len hooks intentionally fail if called later.

## Test/build signals
DWARF2 gen/pass tests validate the binary shape of generated `.debug_info` and `.debug_abbrev`. Tests run with `YASM_TEST_SUITE` should see deterministic producer output.
