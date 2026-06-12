# Research: sources/rust-clippy/clippy_lints/src/matches/manual_filter.rs

## Purpose
Provides helper logic for `MANUAL_FILTER`, detecting manual `Option::filter` implementations in matches, if-let expressions, and `and_then` closures.

## Important APIs/Data Structures
Important helpers are `get_cond_expr`, `peels_blocks_incl_unsafe`, `is_some_expr`, `is_none_expr`, `add_ampersand_if_copy`, `check_and_then_method`, `check_match`, `check_if_let`, and shared `manual_utils::check_with`. `SomeExpr` carries predicate expression, unsafe-block need, and negation state.

## Control Flow
`get_cond_expr` recognizes `if cond { Some(x) } else { None }` or the inverse from a `Some` binding, preserving unsafe-block and negation metadata. `check_and_then_method` handles `opt.and_then(|x| ...)` and suggests `.filter(|x| cond)`, adding `&` for copy scrutinees. `check_match` and `check_if_let` forward pattern/body data to shared manual option utilities and emit `.filter(...)` suggestions, wrapping in braces when required.

## Dependencies
Uses Option constructor/path recognition, HIR closure/match/if data, unsafe-block detection, copy-type checks, snippets, `Sugg`, and the parent matches module's `MANUAL_FILTER` lint.

## Integration Points
Not standalone; called from the matches lint module and from method-chain handling for `and_then`.

## Risks
The logic assumes one branch returns the original binding and the other returns `None`. Unsafe block preservation and copy/reference closure parameters are sensitive to type and syntax.

## Test/Build Signals
Tests should cover match and if-let forms, `and_then`, negated conditions, unsafe blocks, copy versus non-copy options, reference patterns, brace insertion, and non-identity `Some` expressions.
