# Research: sources/yasm/modules/dbgfmts/codeview/cv-dbgfmt.c

## Purpose
`cv-dbgfmt.c` implements the top-level CodeView 8 debug-format module for Yasm. It allocates and destroys module state, appends bytecodes to debug sections with correct offsets, coordinates symbol/line and type generation, and exports the module descriptor.

## Important APIs/Data Structures
- `yasm_cv8_LTX_dbgfmt` is the exported debug-format module descriptor with keyword `cv8`.
- `cv_dbgfmt_create()` allocates `yasm_dbgfmt_cv`, initializes the filename table, stores module pointer and version.
- `cv8_dbgfmt_create()` creates the VC8/CodeView version with version value `8`.
- `cv_dbgfmt_destroy()` releases stored pathnames, filenames, the filename table, and the debug-format object.
- `yasm_cv__append_bc()` appends a bytecode to a section and sets its offset from the previous bytecode.
- `cv_dbgfmt_generate()` calls `yasm_cv__generate_symline()` and `yasm_cv__generate_type()`.

## Control Flow
The module system calls `cv8_dbgfmt_create()` when `cv8` is selected. During debug generation, `cv_dbgfmt_generate()` creates `.debug$S` symbol/line data and type data. Each generator uses `yasm_cv__append_bc()` to maintain sequential section offsets. On teardown, `cv_dbgfmt_destroy()` frees per-file strings and the table.

## Dependencies
The file depends on libyasm debug-format, object, section, bytecode, and memory APIs. It includes `cv-dbgfmt.h` for `yasm_dbgfmt_cv`, `cv_filename`, and generator declarations. `yasm_cv__generate_type()` is declared in the header but implemented outside this listed set.

## Integration Points
Object format or assembler setup selects the `cv8` debug format through `yasm_cv8_LTX_dbgfmt`. `cv-symline.c` depends on `yasm_cv__append_bc()` for all CodeView bytecode insertion. The filename table allocated here is filled by symbol/line generation and later read by bytecode emitters.

## Risks
- Filename table entries are manually initialized and reinitialized on growth; future fields must be added to both paths.
- `object` is unused by creation, so any future object-derived initialization would need explicit wiring.
- Generation order is fixed: symbol/line data before type data. Consumers may rely on section layout.

## Test/Build Signals
Build success requires the module descriptor symbol to link and `cv-type.c` to provide `yasm_cv__generate_type()`. Runtime tests should select `-g cv8`, verify `.debug$S`/type debug sections are produced, and run leak/error checks over create/generate/destroy.
