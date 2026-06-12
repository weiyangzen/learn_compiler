# Research: sources/rust-clippy/tests/ui/unnecessary_literal_bound.rs

## Purpose

This UI test covers `clippy::unnecessary_literal_bound` for generic bounds that constrain literal-associated types in ways that are redundant or misleading.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_literal_bound`. Functions: `returns_lit`, `returns_non_lit`, `conditionally_returns_lit`, `conditionally_returns_non_lit`, `contionally_returns_literals_explicit`, `conditionally_returns_non_lit_explicit`, `trait_method`, `trait_method`, and 2 more. Structs: `Struct`. Traits: `ReturnsStr`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 3 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_literal_bound.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 3 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_literal_bound` (3). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
