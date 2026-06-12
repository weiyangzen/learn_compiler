# Research: sources/llvm-project/polly/lib/External/isl/include/isl/id_to_ast_expr.h

## Purpose
`id_to_ast_expr.h` declares a concrete typed hmap from `isl_id` keys to `isl_ast_expr` values. It exists by configuring and including the generic `hmap.h` template.

## Important APIs/Data Structures
The generated opaque map type is `isl_id_to_ast_expr`. By defining `ISL_HMAP_HAVE_READ_FROM_STR`, this instantiation includes string parsing support. By defining `ISL_HMAP_IS_EQUAL` as `isl_id_to_ast_expr_is_equal`, it includes an exported equality function. `try_get` returns an `isl_maybe_ast_expr`, as indicated by the include of `isl/maybe_ast_expr.h`.

## Control Flow
This header sets `ISL_KEY` to `isl_id`, `ISL_VAL` to `isl_ast_expr`, `ISL_HMAP_SUFFIX` to `id_to_ast_expr`, and `ISL_HMAP` to `isl_id_to_ast_expr`, then includes `isl/hmap.h`. The template emits all concrete function declarations, after which the macros are undefined to prevent pollution.

## Dependencies
The header depends on `isl/id_type.h`, `isl/ast_type.h`, and `isl/maybe_ast_expr.h`. The generated API also depends indirectly on `isl/hmap.h`, `isl/ctx.h`, `isl/maybe.h`, and `isl/printer.h`.

## Integration Points
This map links symbolic ids to AST expressions, making it useful at interfaces where generated AST constructs or expression substitutions are keyed by isl identifiers. It integrates with the hmap implementation through id hashing/equality and ast-expression copy/free/equality/print/read support.

## Risks
The header is only declarations; correctness depends on the matching hmap template instantiation being compiled with compatible key/value operations. String read/write support requires `isl_id` and `isl_ast_expr` textual forms to compose cleanly inside the hmap `{key: value}` syntax. Equality follows the value equality operation used by the instantiation and should not be assumed to perform any normalization beyond that.

## Test/Build Signals
Build tests should include this header and link against the generated implementation. Behavioral tests should allocate a map, set id-to-expression entries, retrieve them through `try_get` and `get`, compare maps with `isl_id_to_ast_expr_is_equal`, print/read round trip, and verify copy-on-write behavior through copies and mutations.
