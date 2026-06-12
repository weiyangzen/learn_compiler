# Research: sources/rust/src/tools/clippy/clippy_lints/src/unwrap_in_result.rs

## Purpose
This file implements `UNWRAP_IN_RESULT`, a restriction lint that warns when a function returning `Result` or `Option` contains `unwrap` or `expect` on the same kind of value.

## Important APIs/Data Structures
- `OptionOrResult` identifies return and receiver kinds and provides diagnostic wording.
- `OptionOrResultFn` stores the active function kind and return type span.
- `UnwrapInResult` maintains a function stack plus the current function state.
- `is_option_or_result` and `is_unwrap_or_expect_call` classify types and call expressions.

## Control Flow
The pass enters function items and impl methods by pushing the previous current function and computing whether the return type is `Option` or `Result`. `check_expr` ignores macro expansions and reports unwrap/expect calls whose receiver kind matches the current function kind, adding the signature note only once per function. Non-function bodies temporarily mask the current function so closures and other nested bodies are not linted as part of the enclosing function.

## Dependencies
It uses `return_ty`, rustc HIR item/body owner APIs, type diagnostics for `Option` and `Result`, method and type-relative call matching, and Clippy diagnostics.

## Integration Points
The pass integrates with late lint traversal and maintains explicit state across nested items/bodies. It handles both method syntax and associated function syntax such as `Result::unwrap(value)`.

## Risks
The lint can be noisy in code that intentionally mixes recoverable and unrecoverable failure. State-stack correctness is important: missed enter/leave handling could leak function context into nested bodies.

## Test/Build Signals
Tests should cover free functions, impl methods, closures inside result functions, option-returning functions, result-returning functions, type-relative calls, unrelated unwraps, and the one-note-per-function behavior. Build failures may follow HIR body owner kind changes.
