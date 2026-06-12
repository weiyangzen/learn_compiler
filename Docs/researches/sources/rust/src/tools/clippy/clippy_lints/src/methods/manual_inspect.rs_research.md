# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_inspect.rs

## Purpose
Detects closures passed to `map` or `map_err` that perform side effects and then return the original value, and suggests `inspect` or `inspect_err`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, arg, name, name_span, msrv)`. `UseKind` classifies uses of the closure parameter. `check_use` uses expression-use analysis to determine whether uses are borrowed, returned, field-accessed, autoderef-compatible, or require deref/copy handling.

## Control Flow
The lint accepts ordinary closures for `Iterator`, `Option`, or `Result` methods, with MSRV gating for `Option`/`Result` inspect APIs. It requires a single immutable by-value parameter, a block body with statements, and a final expression returning the original parameter without adjustments. It walks statements and nested closures to validate all returns and uses. If safe, it builds multipart edits that replace `map`/`map_err`, remove the final return expression, and adjust borrows or parameter references as needed.

## Dependencies
Uses Clippy visitors, expression-use-site helpers, type/field lookup, MSRV, diagnostics, span range utilities, HIR nodes, and rustc adjustment metadata.

## Integration Points
Called from method lint dispatch for `map` and `map_err`. Emits `MANUAL_INSPECT`.

## Risks
This is semantically sensitive because `inspect` borrows rather than moves. The code guards against non-copy moves, deref/freeze issues, returns from different syntax contexts, and expanded spans.

## Test/Build Signals
Tests should cover iterator, option, result, `map_err`, field access, borrowed uses, nested closures, early returns, non-copy values, macro contexts, and MSRV below inspect support.
