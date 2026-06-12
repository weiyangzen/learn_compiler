# Research: sources/llvm-project/polly/lib/External/isl/isl_set_to_ast_graft_list.h

## Purpose
This header declares the generated hash-map API for mapping `isl_set` keys to `isl_ast_graft_list` values.

## Important APIs and Data Structures
It defines template macros for `ISL_KEY`, `ISL_VAL`, `ISL_HMAP_SUFFIX`, and `ISL_HMAP`, then includes `isl/hmap.h` to emit declarations for `isl_set_to_ast_graft_list`. It also enables read-from-string support and names the equality function `isl_set_to_ast_graft_list_plain_is_equal`.

## Control Flow
There is no runtime control flow. The header is a macro-instantiation wrapper around the generic hmap declarations, followed by macro cleanup.

## Dependencies
It includes `isl/set_type.h`, `isl_ast_graft_private.h`, and `isl_maybe_ast_graft_list.h`, and depends on `isl/hmap.h` for the generated API surface.

## Integration Points
AST-building internals include this header to use the concrete map type without knowing the hmap template details. Its declarations must match the macro configuration in `isl_set_to_ast_graft_list.c`.

## Risks
Because it includes a generic template with active macros, missing `#undef` cleanup would pollute later includes. It also exposes an internal AST private type, making this header unsuitable as a stable public API.

## Test/Build Signals
Compilation of AST graft users is the primary signal. Link success verifies that the corresponding implementation object was built with matching template macros.
