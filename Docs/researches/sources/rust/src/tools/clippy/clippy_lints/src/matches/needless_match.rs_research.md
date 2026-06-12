# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/needless_match.rs

## Purpose
Finds identity matches and if-let forms over `Option` and `Result` that simply reconstruct the scrutinee and can be replaced with the original expression.

## Important APIs/Data Structures
Exports `check_match` and `check_if_let`. Helpers classify `Some`/`None` and `Ok`/`Err` arm pairs, compare bound variables with reconstructed expressions, and build expression snippets.

## Control Flow
The checker verifies a two-arm shape, confirms both branches return the same enum family and payload binding as the scrutinee, rejects side-effecting or non-identity forms, then suggests the scrutinee expression directly.

## Dependencies
Uses HIR expression/pattern matching, `MaybeDef`/lang-item resolution via `clippy_utils`, source snippet utilities, and the `NEEDLESS_MATCH` lint.

## Integration Points
Called from the match and if-let paths in the `Matches` pass after macro/cfg filtering. It overlaps conceptually with manual map/ok/err lints but only reports no-op reconstruction.

## Risks
Identity detection must preserve moves, borrows, and type ascription. A false positive would remove code that intentionally changes evaluation or handles distinct enum-like constructors.

## Test/Build Signals
UI tests should include `Option`, `Result`, swapped arms, renamed bindings, reference payloads, if-let else forms, and cases that resemble identity but transform the payload.
