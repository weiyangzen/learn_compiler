# Research: sources/sparse/show-parse.c

## Purpose
`show-parse.c` is a debugging and testing printer for Sparse parse/evaluation results. It can dump symbols, type names, statements, and expressions as a pseudo assembly-like text form.

## Important APIs/Data Structures
Exported APIs include `debug_symbol()`, `modifier_string()`, `modifier_name()`, `show_symbol_list()`, `show_as()`, `builtin_typename()`, `builtin_type_suffix()`, `builtin_ctypename()`, `show_type()`, `show_typename()`, `show_symbol()`, `show_statement()`, `show_symbol_expr_init()`, and `show_expression()`. Internal helpers use `struct type_name` to prepend and append declarator text around a center point, allowing C declarator shapes such as pointers, arrays, and functions.

## Control Flow
Symbol printing starts in `show_symbol()` and delegates to `show_type()`, then prints struct/union members, function statements, or initializers depending on the base type. Statement printing dispatches on `stmt->type`, generating labels and pseudo registers with `new_label()` and `new_pseudo()`. Expression printing dispatches on `expr->type`, recursively emits operands, and returns the pseudo id containing the expression result. Type rendering walks `sym->ctype.base_type` in `do_show_type()` while collecting modifiers and address spaces.

## Dependencies
The file depends on Sparse parser data structures from `parse.h`, `symbol.h`, `scope.h`, `expression.h`, `target.h`, token stream names, and helper functions such as `show_ident()`, `show_special()`, `get_expression_value()`, and `warning()`.

## Integration Points
The declarations in `symbol.h` expose this file's printers to parser, evaluator, diagnostics, and debugging clients. The generated text is not a production backend; it is a readable trace for tests and development.

## Risks
The type-name buffer is fixed size and uses `vsprintf()`, so extreme declarators can overflow. Many output paths are marked `FIXME`, especially bitfield stores, context expression printing, and lvalue/load distinction. Several expression types are expected to be gone after evaluation and only warn if encountered.

## Test/Build Signals
Build signals are compile-time coverage of all enum cases and linker resolution of printer APIs. Runtime signals include parse dumps for declarations, initializers, calls, conditionals, loops, labels, and invalid post-evaluation expressions.
