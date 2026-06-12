# Research: sources/rust/compiler/rustc_pattern_analysis/src/errors.rs

## Purpose

This rustc-feature-gated file defines diagnostic payloads emitted by pattern analysis. The structures cover uncovered match witnesses, overlapping range endpoints, exclusive range gaps, `non_exhaustive_omitted_patterns` lint messages, misplaced lint levels on individual arms, and invalid mixes of deref patterns with normal constructors.

## Important APIs/Data Structures

- `Uncovered` is a subdiagnostic that formats up to three missing witness patterns and a remainder count.
- `Uncovered::new` converts `WitnessPat` values into printable strings via `RustcPatCtxt::print_witness_pat`.
- `OverlappingRangeEndpoints` and `Overlap` describe singleton endpoint overlaps between ranges.
- `ExclusiveRangeMissingMax`, `ExclusiveRangeMissingGap`, and `GappedRange` provide diagnostics and suggestions for exclusive ranges that skip a likely intended endpoint.
- `NonExhaustiveOmittedPattern` reports explicit-variant omissions for foreign non-exhaustive enums.
- `NonExhaustiveOmittedPatternLintOnArm` warns when the lint level was placed on a match arm rather than the whole match.
- `MixedDerefPatternConstructors` reports unsupported combinations of deref patterns and normal constructors.

## Control Flow

This file has no analysis logic beyond `Uncovered::new`. Diagnostic instances are constructed by `rustc.rs` lint callbacks and `lints.rs`, then emitted through rustc diagnostic APIs. The macro attributes from `rustc_macros` encode labels, notes, help text, suggestions, and pluralization selectors.

## Dependencies

It depends on `rustc_macros::{Diagnostic, Subdiagnostic}`, `rustc_middle::ty::Ty`, `rustc_span::Span`, and crate rustc aliases for `RustcPatCtxt` and `WitnessPat`. It is only compiled with the `rustc` feature via `lib.rs`.

## Integration Points

`RustcPatCtxt` emits `OverlappingRangeEndpoints`, `ExclusiveRangeMissingMax`, `ExclusiveRangeMissingGap`, and `MixedDerefPatternConstructors`. `lints.rs` emits `NonExhaustiveOmittedPattern` and `NonExhaustiveOmittedPatternLintOnArm`. `Uncovered` is the shared wrapper that turns witness patterns into user-facing missing-pattern labels.

## Risks

The diagnostics assume witness vectors passed to `Uncovered::new` are non-empty; callers must enforce this. Suggestions for exclusive ranges are marked maybe-incorrect and rely on range pretty-printing in `rustc.rs`. Any mismatch between diagnostic field names and fluent/macro strings can break compilation. The deref-pattern diagnostic depends on the two spans accurately identifying the smart-pointer match mode conflict.

## Test/Build Signals

Build signals are macro expansion and rustc diagnostic compilation under the `rustc` feature. Behavioral signals come from UI tests for exhaustiveness, overlapping range endpoints, non-contiguous range endpoints, non-exhaustive omitted patterns, and deref patterns.
