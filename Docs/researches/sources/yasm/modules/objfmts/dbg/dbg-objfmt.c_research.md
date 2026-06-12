# Research: sources/yasm/modules/objfmts/dbg/dbg-objfmt.c

## Purpose
This file implements a diagnostic object format named `dbg`. It records object-format lifecycle calls, section switches, object dumps, and symbol-table dumps so developers can inspect what the assembler passes to an object-format backend.

## Important APIs/Data Structures
The private `yasm_objfmt_dbg` structure embeds `yasm_objfmt_base` and stores a `FILE *dbgfile`. The module descriptor is `yasm_dbg_LTX_objfmt`. Key callbacks are `dbg_objfmt_create()`, `dbg_objfmt_output()`, `dbg_objfmt_destroy()`, `dbg_objfmt_add_default_section()`, `dbg_objfmt_init_new_section()`, `dbg_objfmt_section_switch()`, and `dbg_objfmt_get_special_sym()`.

## Control Flow
Creation opens a temporary file and writes `create()`. While assembly proceeds, section callbacks append trace messages and ensure `.text` labels/sections exist. Output first copies the temporary trace to the real output file, reassigns `dbgfile` to the output file, then prints the full `yasm_object` and symbol table. Destroy writes `destroy()` and frees the object-format structure.

## Dependencies
The file depends on `util.h`, `libyasm.h`, temporary files, Yasm object/section APIs, value-parameter printing, object printing, and symbol-table printing. It supports only the `null` debug format.

## Integration Points
The module descriptor advertises keyword `dbg`, extension `dbg`, 32-bit default bits, no directives, no standard macros, and the callback table consumed by the generic Yasm object-format interface. Section switching delegates actual section lookup to `yasm_object_get_general()`.

## Risks
`dbg_objfmt_create()` returns null on temporary-file failure after printing a message to stderr, but does not free the allocated object-format structure on that path. `dbg_objfmt_destroy()` does not close `dbgfile`; after output this is the caller-owned output file, but before output it is a temporary file. The backend intentionally defines `.text` in every new section initialization, which is diagnostic behavior rather than production object-format semantics.

## Test/Build Signals
`CMakeLists.txt` and `Makefile.inc` in the same directory register this source as `objfmt_dbg`. Useful verification is assembling with `-f dbg` and confirming the trace includes lifecycle calls, section switches, object content, and symbol-table output.
