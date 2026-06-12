# Research: sources/rust/compiler/rustc_pattern_analysis/src/lints.rs

## Purpose

This file implements the pattern-analysis side of the `non_exhaustive_omitted_patterns` lint. It traverses matched pattern columns to find visible variants of foreign `#[non_exhaustive]` enums that were not explicitly mentioned, even when the overall match is exhaustive.

## Important APIs/Data Structures

- `collect_nonexhaustive_missing_variants` recursively walks a `PatternColumn` and returns `WitnessPat` values for omitted variants.
- `lint_nonexhaustive_missing_variants` is the public crate-internal entry point used by `rustc::analyze_match`.
- It uses `PatternColumn`, `Constructor`, `WitnessPat`, `RustcPatCtxt`, `RevealedTy`, `MatchArm`, and diagnostics from `errors.rs`.

## Control Flow

`lint_nonexhaustive_missing_variants` first checks the lint level at the whole match. If the lint is active, it calls `collect_nonexhaustive_missing_variants`; if witnesses are found, it emits `NonExhaustiveOmittedPattern`. If the lint is allowed on the whole match, it scans individual arms for non-allow specifications and emits `NonExhaustiveOmittedPatternLintOnArm`, preserving old-user feedback for arm-level attributes.

`collect_nonexhaustive_missing_variants` gets the column head type, analyzes constructors with `PatternColumn::analyze_ctors`, skips columns with no present constructors, adds missing visible variants for foreign non-exhaustive enums, then specializes recursively into fields of present constructors and reconstructs nested witness patterns.

## Dependencies

The file depends on `rustc_session::lint::builtin::NON_EXHAUSTIVE_OMITTED_PATTERNS`, `rustc_span::ErrorGuaranteed`, tracing instrumentation, and crate modules `errors`, `pat_column`, `constructor`, and `rustc`.

## Integration Points

`rustc::analyze_match` invokes this only for refutable patterns and only when the normal usefulness report has no non-exhaustiveness witnesses, avoiding redundant diagnostics. `PatternColumn` provides the separate linear traversal used for this lint instead of reusing the exponential usefulness matrix traversal.

## Risks

The lint deliberately refuses to handle a column where no constructors are present, for consistency with nested cases; changing that could create inconsistent diagnostics. Recursive witness reconstruction assumes `WitnessPat::wild_from_ctor` fields align with specialized columns. It must stay separate from core exhaustiveness to avoid turning a lint into an error path.

## Test/Build Signals

Primary signals are rustc UI tests for `non_exhaustive_omitted_patterns` and diagnostics for lint placement. Build signals include successful compilation with the `rustc` feature and diagnostic macro field validation in `errors.rs`.
