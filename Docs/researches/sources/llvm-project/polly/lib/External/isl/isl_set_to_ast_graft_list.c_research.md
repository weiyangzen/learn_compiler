# Research: sources/llvm-project/polly/lib/External/isl/isl_set_to_ast_graft_list.c

## Purpose
This file instantiates a hash-map type from `isl_set` keys to `isl_ast_graft_list` values. It supports AST generation code that associates set domains with graft lists.

## Important APIs and Data Structures
The generated map type is `isl_set_to_ast_graft_list`. Keys are `isl_set`; values are `isl_ast_graft_list`. Equality is configured with `isl_set_plain_is_equal` for keys and pointer identity for graft-list values via `isl_ast_graft_list_is_identical`. Printing uses `isl_printer_print_set` and `isl_printer_print_ast_graft_list`; reading uses `isl_stream_read_set` and `isl_stream_read_ast_graft_list`.

## Control Flow
The file is preprocessor-driven. It defines hash-map template macros and includes `isl/hmap_templ.c`, which generates allocation, lookup, insertion, copy/free, print, equality, and optional read-from-string/read-from-stream support.

## Dependencies
It includes `isl/ctx.h`, `isl/set_type.h`, `isl_ast_graft_private.h`, and its companion header. The implementation depends on the generic `hmap_templ.c` and on set/graft parser and printer functions.

## Integration Points
This map is an internal bridge between set domains and AST graft lists in AST construction. It lets code group or retrieve generated AST fragments by exact set identity/equality.

## Risks
Value equality is pointer identity, not deep equality, so semantically equal but separately allocated graft lists compare different. Template macro definitions must match the header or ABI/symbol mismatches can occur.

## Test/Build Signals
Build success verifies that `isl_ast_graft_list` printer/reader declarations are visible. Behavioral signals come from AST generation tests that store, retrieve, compare, print, or parse set-to-graft-list maps.
