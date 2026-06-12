# Research: sources/rust-clippy/clippy_lints/src/misc_early/redundant_at_rest_pattern.rs

## Purpose
Implements `REDUNDANT_AT_REST_PATTERN`, which detects slice patterns of the form `[binding @ ..]` where the entire slice can be bound directly.

## Important APIs/Data Structures
The helper exposes `check(cx, pat)`. It matches `PatKind::Slice` with exactly one element, then requires that element to be an identifier pattern with a rest subpattern.

## Control Flow
The function skips external macros, confirms the exact `[ident @ ..]` syntactic shape, and emits a machine-applicable suggestion replacing the whole slice pattern with the binding plus any binding-mode prefix.

## Dependencies
It depends on AST `Pat`/`PatKind`, `EarlyContext`, `LintContext` for source-map access, and `span_lint_and_sugg`.

## Integration Points
`misc_early/mod.rs` calls this from `check_pat` after the shared external-macro guard. It shares the early lint pass with other pattern lints.

## Risks
The check is intentionally narrow and only handles a single-element slice pattern whose element is an identifier binding over rest. It may not detect semantically similar patterns with extra syntactic noise.

## Test/Build Signals
Tests should cover `[all @ ..]`, `ref all @ ..`, non-slice patterns, slices with other elements, and macro-generated patterns. Build signals are mostly AST pattern-shape changes.
