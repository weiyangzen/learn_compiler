# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_bool_then.rs

## Purpose
This file implements bidirectional assists between `if` expressions returning `Option` and `bool::then` method calls. `convert_if_to_bool_then` collapses `if cond { Some(x) } else { None }` into `cond.then(|| x)`, while `convert_bool_then_to_if` expands `bool.then(|| x)` into an `if` returning `Some(x)` or `None`.

## Important APIs/Data Structures
- `convert_if_to_bool_then(acc, ctx)` validates an `ast::IfExpr`, identifies the `None` branch and `Some` payloads, and builds a method call.
- `convert_bool_then_to_if(acc, ctx)` validates the selected method resolves to `bool::then`, extracts the closure body, and builds an `if` expression.
- `option_variants` resolves `core::option::Option` variants with `FamousDefs`.
- `is_invalid_body` rejects bodies with `return`, `?`, or non-`Some(...)` tail values.
- `block_is_none_variant` recognizes a block whose lone tail resolves to the `None` variant.

## Control Flow
For `if` to `then`, the handler requires the cursor on the `if` token, rejects pattern conditions and `else if`, resolves `Option::{None, Some}`, determines whether the condition must be inverted based on which branch is `None`, validates that the value branch only tails through `Some(...)`, strips `Some(...)` wrappers from all tail expressions, unwraps trivial blocks, parenthesizes complex conditions, and replaces the full `if` expression with a `.then(|| ...)` call.

For `then` to `if`, the handler requires selection on a method name, extracts the closure argument, resolves the method to an associated item on `bool`, wraps all tail values in `Some(...)`, strips redundant parens around the receiver condition, creates an `else { None }`, and replaces the method call.

## Dependencies
The file uses `hir` semantics and symbols, `FamousDefs`, syntax helper traversal utilities, `itertools::Itertools::exactly_one`, `SyntaxEditor`, `SyntaxFactory`, and local helpers for boolean inversion and trivial block unwrapping.

## Integration Points
Both assists are registered as `refactor_rewrite` actions. They depend on semantic resolution of `Option` and `bool::then`, so they integrate with minicore/test fixtures and normal rust-analyzer HIR resolution.

## Risks
The transformation is only correct when all effective branch tails are `Some` or `None` as expected. Returns, try expressions, breaks with values, nested blocks, and pattern conditions are key edge cases. Parentheses around complex conditions are manually determined through an expression-kind list, so new expression kinds may need review.

## Test/Build Signals
Tests cover basic conversions, inverted conditions, branch validation, rejection of `else if`, pattern-condition and invalid-body cases, closure body shape, and semantic verification of `bool::then`. Coverage markers track chained `else if` rejection and invalid pattern/body cases.
