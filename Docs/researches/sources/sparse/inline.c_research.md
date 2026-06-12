# Research: sources/sparse/inline.c

## Purpose
`inline.c` implements sparse's tree-level inliner. It copies function statement/expression trees, remaps symbols for local variables, labels, arguments, and return targets, and rewrites call expressions into statement expressions.

## Important APIs/Data Structures
- Public APIs are `inline_function(struct expression *expr, struct symbol *sym)` and `uninline(struct symbol *sym)`.
- Core helpers copy AST nodes: `copy_expression()`, `copy_one_statement()`, `copy_statement()`, `copy_asm_operands()`, `copy_symbol_list()`, and `create_symbol_list()`.
- Symbol replacement uses `symbol->replace`, managed by `set_replace()`, `unset_replace()`, and `unset_replace_list()`.
- Handles `struct expression`, `struct statement`, `struct symbol`, statement/expression/symbol lists, and inline asm operands.

## Control Flow
`inline_function()` validates that the callee has an inline statement, creates a compound statement expression, clones inline-local symbols, creates argument declaration symbols initialized by call arguments, copies the callee body, attaches an optional argument declaration statement, then clears replacement links. `copy_expression()` and `copy_one_statement()` recursively duplicate only the parts that need remapping, often reusing immutable/value nodes. `uninline()` rebuilds a function body from `inline_stmt` when inlining must be undone.

## Dependencies
It depends on `lib.h`, allocators, tokens, parser statements, symbols, expressions, and evaluator behavior for generic expressions.

## Integration Points
`expand.c` calls `inline_function()` when expanding calls to symbols with `MOD_INLINE`. `linearize.c` recognizes compound statements marked `inline_fn` and emits `OP_INLINED_CALL` with argument pseudos. Parser/evaluator code must populate `inline_stmt` and `inline_symbol_list`.

## Risks
- Replacement links are not reentrant; recursive or nested inline copying can corrupt mappings if not guarded by `fn->expanding`.
- Missing replacement emits warnings and can leak references to the original function's locals.
- Copying must stay in sync with every `EXPR_*` and `STMT_*` variant.
- Inline asm operands and labels require special copying to preserve semantics.

## Test/Build Signals
Tests should cover inline functions with locals, arguments, returns, labels/gotos, switch/case, loops, statement expressions, initializers, `_Generic`, and inline asm. Build warnings about unhandled expression/statement types are important regression signals.
