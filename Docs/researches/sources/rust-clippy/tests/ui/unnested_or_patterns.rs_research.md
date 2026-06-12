# Research: sources/rust-clippy/tests/ui/unnested_or_patterns.rs

## Purpose

This UI test exercises `clippy::unnested_or_patterns`, checking nested `|` alternatives in patterns that can be flattened.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnested_or_patterns`, `clippy::cognitive_complexity`, `clippy::match_ref_pats`, `clippy::upper_case_acronyms` and related diagnostics. Functions: `main`, `msrv_1_52`, `msrv_1_53`, `or_in_local`, `or_in_param`, `issue15219`. Structs: `S`, `TS`, `Foo`. Modules: `issue9952`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue9952` isolate issue regressions and non-lint cases. Expected diagnostics are encoded with 21 `//~` annotations.

## Dependencies

UI directives/features: `[feature(box_patterns)`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnested_or_patterns.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 21 expected diagnostic annotations. Most common expected diagnostics: `unnested_or_patterns` (21). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
