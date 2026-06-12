# Research: sources/rust-clippy/clippy_lints/src/unwrap_in_result.rs

## Purpose
Implements `UNWRAP_IN_RESULT`, a restriction lint for `unwrap` or `expect` inside functions returning `Result` or `Option` of the same kind.

## Important APIs/Data Structures
`UnwrapInResult` stores a stack of `Option<OptionOrResultFn>` plus `current_fn`. `OptionOrResult` classifies function return type and unwrap receiver kind; `is_option_or_result` and `is_unwrap_or_expect_call` perform type classification.

## Control Flow
The pass pushes function-return context when entering free functions and impl methods, restores it on exit, masks nested non-function bodies, and checks each expression for method or type-relative `unwrap`/`expect`. The first lint per function also notes the return type span and suggests `?` or `map_err`.

## Dependencies
Uses `clippy_utils::return_ty`, rustc HIR item/body ownership APIs, typeck result lookup, diagnostic symbols for Option/Result, and late lint diagnostics.

## Integration Points
Integrated as a stateful late lint pass that tracks nested bodies correctly, so closures or consts inside a result-returning function do not inherit the outer function context.

## Risks
The lint is intentionally restrictive and can flag deliberate panics. Correct stack handling is essential; missing enter/leave cases would leak state across nested items. Type-relative and method-call forms must both stay covered.

## Test/Build Signals
Tests should cover Result and Option functions, nested closures/items, impl methods, type-relative calls, receiver method calls, expansion skips, and one-time signature notes. Build signals include body owner API compatibility.
