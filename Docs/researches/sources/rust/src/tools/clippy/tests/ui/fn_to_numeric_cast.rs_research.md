# Research: sources/rust/src/tools/clippy/tests/ui/fn_to_numeric_cast.rs

## Purpose
This Clippy UI test fixture exercises casts from function items or pointers to numeric types. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Casting to usize is OK and should not warn; Cast `f` (a `FnDef`) to `fn()` should not warn; Casting to usize is OK and should not warn.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::fn_to_numeric_cast`, `clippy::fn_to_numeric_cast_with_truncation`.
- Rust lint/feature attributes also shape compilation: `function_casts_as_integer`.
- Callable entry points and helpers include `foo`, `test_function_to_numeric_cast`, `f`, `test_function_var_to_numeric_cast`, `fn_with_fn_args`, `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (28 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 86 lines, 75 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::fn_to_numeric_cast`, `clippy::fn_to_numeric_cast_with_truncation`.
- Inline annotations provide 28 local diagnostic expectations for stderr comparison.
