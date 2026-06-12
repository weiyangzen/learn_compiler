# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/redundant_at_rest_pattern.rs

## Purpose
Implements the helper for `REDUNDANT_AT_REST_PATTERN`, simplifying slice patterns that bind the entire slice with `[all @ ..]`.

## Important APIs/Data Structures
The helper `check(cx, pat)` inspects AST `PatKind::Slice`, `PatKind::Ident`, and `PatKind::Rest`, and uses binding annotations to preserve `ref`/`mut` prefixes in the suggestion.

## Control Flow
The check rejects external macro spans, then matches a slice pattern with exactly one element. If that element is an identifier binding whose subpattern is rest, it suggests replacing the whole pattern with just the binding and its annotation prefix.

## Dependencies
Depends on AST pattern forms, `EarlyContext`, `LintContext`, `span_lint_and_sugg`, and `Applicability::MachineApplicable`.

## Integration Points
Called from `MiscEarlyLints::check_pat`; the lint declaration is in `misc_early/mod.rs`.

## Risks
The rewrite changes the matched value type in common cases noted by the lint docs, so it is useful but can affect code assumptions around slices versus original containers.

## Test/Build Signals
Tests should cover `[x @ ..]`, binding annotations, non-singleton slice patterns, ordinary rest patterns, macro-generated patterns, and contexts such as `if let` and match arms.
