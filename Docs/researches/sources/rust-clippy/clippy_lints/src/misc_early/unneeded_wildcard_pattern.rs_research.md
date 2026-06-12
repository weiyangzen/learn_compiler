# Research: sources/rust-clippy/clippy_lints/src/misc_early/unneeded_wildcard_pattern.rs

## Purpose
Implements `UNNEEDED_WILDCARD_PATTERN`, detecting wildcard patterns adjacent to a rest pattern where the rest pattern can already match those elements.

## Important APIs/Data Structures
The helper exposes `check(cx, pat)` and a private `span_lint(cx, span, only_one)` wrapper. It handles tuple, tuple-struct, and struct patterns using `PatKind`, `PatFieldsRest`, and span composition.

## Control Flow
For tuple-like patterns, it finds the rest pattern index and scans contiguous wildcards immediately before and after it, emitting removal suggestions over the wildcard/rest-adjacent span. For struct patterns, where `..` appears as separate rest metadata at the end, it scans trailing wildcard fields before the rest span and emits the same kind of suggestion.

## Dependencies
It depends on AST pattern shapes, `EarlyContext`, `Span`, and `span_lint_and_sugg` with machine-applicable empty replacement suggestions.

## Integration Points
`misc_early/mod.rs` invokes this from `check_pat`. It complements `UNNEEDED_FIELD_PATTERN`; this file focuses on wildcard/rest adjacency rather than wildcard fields generally.

## Risks
The lint intentionally changes patterns like `_, ..` to `..`, which can alter the minimum number of elements matched, as noted in the lint docs. Although the wildcard is unused, developers may rely on the shape constraint for readability or refactoring checks.

## Test/Build Signals
Tests should cover left and right adjacency around `..`, multiple wildcards, struct trailing fields before `..`, and cases where wildcards are not adjacent. Span-removal tests are important because suggestions use empty replacements.
