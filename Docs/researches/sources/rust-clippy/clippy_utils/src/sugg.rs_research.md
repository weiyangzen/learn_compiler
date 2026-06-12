# Research: sources/rust-clippy/clippy_utils/src/sugg.rs

## Purpose
This module builds diagnostic suggestions that preserve Rust expression precedence, macro context, indentation, and applicability. It is the main utility layer for turning HIR/AST expressions and spans into replacement strings.

## Important APIs/data structures
`Sugg<'a>` represents non-parenthesized text, maybe-parenthesized text, binary operations, and unary operations. Constants `ZERO`, `ONE`, and `EMPTY` provide common suggestions. Public builders include `hir`, `hir_opt`, `hir_with_applicability`, `hir_with_context`, `hir_from_snippet`, `ast`, `make_unop`, `make_assoc`, and `make_binop`. `DiagExt` adds item insertion/removal helpers to diagnostics. `DerefClosure` and `deref_closure_args` build closure argument deref/borrow suggestions.

## Control flow
Expression constructors classify HIR or AST nodes by whether they need parentheses and preserve binary operator structure. `make_assoc` compares precedence and associativity, with special handling for shift/arithmetic combinations, before constructing a `BinOp`. Unary `Neg` and `Not` can cancel matching unary forms or invert comparison operators. Diagnostic extension methods compute line indentation before inserting or removing items. The closure deref path uses `ExprUseVisitor` with `DerefDelegate` to rewrite only relevant borrows/projections in a closure body.

## Dependencies
The module depends on `crate::source` snippet helpers, `crate::ty::expr_sig`, `crate::higher`, `get_parent_expr_for_hir`, rustc AST/HIR expression kinds, typeck expression-use visitor APIs, `Applicability`, spans, and operator parser metadata.

## Integration points
Lint code uses `Sugg` whenever it needs to combine expression snippets with operators or method calls without changing precedence. `DiagExt` integrates directly with rustc diagnostics, and `deref_closure_args` supports lints that simplify iterator closure patterns.

## Risks
Suggestion correctness depends on accurate source snippets and rustc precedence metadata. Macro spans, missing snippets, projections, overloaded deref, closure captures, and function signatures can force downgraded or unspecified applicability. The closure rewrite logic is necessarily conservative and can skip or lower confidence for complex call/projection cases.

## Test/build signals
The file contains unit tests for return/block transformations, binary parentheses, unary parentheses, and `!` comparison inversion. Broader signals are Clippy UI suggestion tests and rustc API compatibility for `ExprUseVisitor`.
