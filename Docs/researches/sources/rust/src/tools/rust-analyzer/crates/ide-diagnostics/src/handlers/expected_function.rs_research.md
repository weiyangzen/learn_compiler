# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/expected_function.rs

## Purpose
This handler reports calls made on non-callable values.

## Important APIs/Data Structures
`expected_function` consumes `hir::ExpectedFunction` and uses `HirDisplay` to render the found type in rustc hard error `E0618`.

## Control Flow
The function builds a diagnostic at the call expression pointer with message `expected function, found ...`. It has no fix branch and does not mark `.stable()` locally.

## Dependencies
It depends on HIR type display, `DiagnosticsContext`, and diagnostic construction helpers.

## Integration Points
HIR determines callability and supplies the expression/type. This handler renders errors for values like integers and strings while relying on HIR to avoid false positives for callable traits.

## Risks
The missing `.stable()` differs from many adjacent handlers and may affect stability metadata. Callable trait support must remain correct in HIR to avoid bad diagnostics.

## Test/Build Signals
Tests cover integer and string calls and a no-error case for `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce`.
