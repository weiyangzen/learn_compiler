# Research: sources/llvm-project/polly/lib/External/isl/isl_id_to_ast_expr.c

## Purpose

`isl_id_to_ast_expr.c` instantiates isl's generic hash-map template for maps from `isl_id` keys to `isl_ast_expr` values.

## Important APIs and Data Structures

- Defines `ISL_KEY isl_id`, `ISL_VAL isl_ast_expr`, `ISL_HMAP_SUFFIX id_to_ast_expr`, and `ISL_HMAP isl_id_to_ast_expr`.
- Equality uses pointer equality for ids and `isl_ast_expr_is_equal()` for values.
- Printing uses `isl_printer_print_id()` and `isl_printer_print_ast_expr()`.
- Reading from strings is enabled through `ISL_HMAP_HAVE_READ_FROM_STR`, `isl_stream_read_id()`, and `isl_stream_read_ast_expr()`.
- Includes `<isl/hmap_templ.c>` to generate the API.

## Control Flow

There is no hand-written control flow beyond macro setup. The included template generates allocation, lookup/update, equality, printing, reading, copy/free, and iteration behavior for this key/value pair.

## Dependencies

The file includes `isl/id_to_ast_expr.h`, `isl/id.h`, and `isl_ast_private.h`, then depends on the generic hmap template and id/AST expression stream/printer APIs.

## Integration Points

This map type is used where AST generation or annotation needs to associate symbolic ids with AST expressions. It relies on `isl_id` interning so key equality can be pointer equality.

## Risks

Pointer equality for ids is correct only if ids are allocated through isl's interning API. Value equality depends on AST expression equality semantics. Template-generated read/print behavior must stay compatible with the declared key/value stream functions.

## Test and Build Signals

Build signals are successful template expansion and linking of generated `isl_id_to_ast_expr_*` symbols. Tests should cover insertion/lookup, pointer-equal id keys, equality of maps with equal AST expressions, string read/print round trips, and cleanup of key/value references.
