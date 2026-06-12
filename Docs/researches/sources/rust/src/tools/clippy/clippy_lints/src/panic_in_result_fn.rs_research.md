# Research: sources/rust/src/tools/clippy/clippy_lints/src/panic_in_result_fn.rs

## Purpose

Warns when a non-closure function returning `Result` contains `panic!` or assertion macros, encouraging returning `Err` instead.

## Important APIs/Data Structures

`PanicInResultFn` is a `LateLintPass`. `check_fn` identifies eligible functions by return type. `lint_impl_body` traverses the body and collects panic/assertion macro spans.

## Control Flow

`check_fn` skips closures, maps the function owner, and tests whether the return type is the `Result` diagnostic item. The body visitor uses `root_macro_call_first_node`, ignores always-const contexts, records panic/assert macro spans, and emits one function-level lint with notes at each panic.

## Dependencies

Depends on Clippy macro utilities, expression visitors, return-type helper, const-context detection, rustc HIR function metadata, and diagnostics.

## Integration Points

Standalone lint pass. It integrates with Clippy's macro classification so it catches `panic!`, `assert!`, `assert_eq!`, and `assert_ne!` at the macro-call root.

## Risks

It does not inspect callees, so helper functions that panic are out of scope. It intentionally ignores const contexts inside functions.

## Test/Build Signals

Signals include UI tests for Result-returning functions, assertions, closures skipped, non-Result functions, const blocks, and multiple panic notes.
