# Research: sources/rust-clippy/clippy_lints/src/panic_in_result_fn.rs

## Purpose
Restricts panics and assertions inside functions that return `Result`.

## Important APIs/Data Structures
Defines `PANIC_IN_RESULT_FN` and a `PanicInResultFn` late lint pass. `lint_impl_body` scans the body for panicking macro spans.

## Control Flow
`check_fn` skips closures, checks whether the function return type is the `Result` diagnostic item, and scans expressions for root macro calls to `panic!`, `assert!`, `assert_eq!`, or `assert_ne!`, excluding always-const contexts.

## Dependencies
Uses macro utilities, `for_each_expr`, `return_ty`, `is_inside_always_const_context`, `FnKind`, and rustc diagnostics.

## Integration Points
Standalone late lint pass over functions. It reports at the function span and notes all found panic/assert macro spans.

## Risks
It does not inspect callees, so indirect panics are not reported. It skips closures even if they are nested in Result-returning functions.

## Test/Build Signals
Tests should include direct panics, assert macros, const contexts, closures, non-Result return types, and multiple macro spans.
