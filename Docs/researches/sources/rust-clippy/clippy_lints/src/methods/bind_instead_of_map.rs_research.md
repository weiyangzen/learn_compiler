# Research: sources/rust-clippy/clippy_lints/src/methods/bind_instead_of_map.rs

## Purpose
Detects `and_then` or `or_else` calls that only wrap their closure result back into `Some`, `Ok`, or `Err`, and suggests `map` or `map_err`. It also detects no-op forms like `option.and_then(Some)`.

## Important APIs/Data Structures
Public entry points are `check_and_then_some`, `check_and_then_ok`, and `check_or_else_err`. `BindInsteadOfMap` stores the variant lang item and bad/good method names. Methods include `lint_closure_autofixable`, `lint_closure`, `check`, and `is_variant`.

## Control Flow
Each wrapper configures `BindInsteadOfMap` for `Option::Some`, `Result::Ok`, or `Result::Err`. The core check verifies the receiver ADT matches the variant family, inspects closure or path arguments, removes redundant wrapper constructors from return expressions, and emits either a direct replacement or a multipart method/body suggestion.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, block peeling, return-expression visitors, and `contains_return` from the methods module. Rustc HIR and lang-item resolution identify closures, constructors, and receiver ADTs.

## Integration Points
Called by the main methods lint dispatcher when it recognizes relevant method names. It emits the `BIND_INSTEAD_OF_MAP` lint.

## Risks
Closures containing `return` or nested control flow can change behavior if wrapper calls are removed incorrectly. The implementation checks return expressions and avoids suggestions when constructor recognition is uncertain.

## Test/Build Signals
Tests should cover `Option::and_then(Some)`, closure wrappers, multiple returns, `Result::and_then(Ok)`, `Result::or_else(Err)`, macro spans, and cases with `return` inside closure bodies.
