# Research: sources/rust-clippy/tests/ui/unnecessary_to_owned_on_split.rs

## Purpose

This UI test targets unnecessary ownership conversions on string split iterators and similar borrowed substring flows.

## Important APIs/Data Structures

Primary lint surface: `clippy::single_char_pattern`, `clippy::to_string_trait_impl`. Functions: `as_ref`, `to_string`, `main`. Structs: `Issue12068`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_to_owned_on_split.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 9 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_to_owned` (9). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
