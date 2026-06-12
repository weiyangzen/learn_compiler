# Research: sources/rust/src/tools/clippy/clippy_lints/src/option_env_unwrap.rs

## Purpose

Implements OPTION_ENV_UNWRAP, warning when `option_env!(...).unwrap()` or `.expect()` turns a compile-time environment lookup into a runtime panic.

## Important APIs/Data Structures

`OptionEnvUnwrap` is an `EarlyLintPass`. Its `check_expr` matches AST method calls named `unwrap` or `expect` whose receiver span directly comes from `option_env!`.

## Control Flow

During early AST traversal, the pass inspects method-call expressions, checks the method segment name, uses `is_direct_expn_of` to verify the receiver macro expansion, and emits help suggesting `env!`.

## Dependencies

Depends on rustc AST expression/method-call nodes, early lint context, Clippy macro expansion utilities, symbols, and diagnostics.

## Integration Points

Registered as its own lint pass rather than through the operators hub. Running early lets it inspect macro expansion shape before HIR lowering details matter.

## Risks

It only catches direct method calls on the macro result; intermediate bindings or combinators are out of scope.

## Test/Build Signals

Signals include UI tests for `option_env!().unwrap()`, `.expect()`, non-direct receivers, and diagnostics recommending `env!`.
