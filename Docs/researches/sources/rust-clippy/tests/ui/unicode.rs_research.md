# Research: sources/rust-clippy/tests/ui/unicode.rs

## Purpose

This UI test covers Clippy's Unicode literal diagnostics, including invisible characters, non-NFC text, non-ASCII literals, and explicit escape forms that should remain accepted.

## Important APIs/Data Structures

Primary lint surface: `clippy::invisible_characters`, `clippy::unicode_not_nfc`, `clippy::non_ascii_literal`. Functions: `zero`, `canon`, `uni`, `single_quote`, `issue_7739`, `allowed`, `denied`, `main`. Modules: `non_ascii_literal`, `issue_8263`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `non_ascii_literal`, `issue_8263` isolate issue regressions and non-lint cases. Expected diagnostics are encoded with 8 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unicode.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 8 expected diagnostic annotations. Most common expected diagnostics: `non_ascii_literal` (4), `invisible_characters` (3), `unicode_not_nfc` (1). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
