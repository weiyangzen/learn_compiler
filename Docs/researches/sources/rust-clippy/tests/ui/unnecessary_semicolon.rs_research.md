# Research: sources/rust-clippy/tests/ui/unnecessary_semicolon.rs

## Purpose

This UI test targets `clippy::unnecessary_semicolon` in functions, blocks, macro contexts, and statement positions where extra semicolons are redundant.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_semicolon`, `clippy::single_match`. Functions: `no_lint`, `main`, `borrow_issue`, `no_borrow_issue`, `issue14100`, `issue15426`.

## Control Flow

`main` drives the primary positive and negative examples; match expressions cover branch-sensitive diagnostics. Expected diagnostics are encoded with 4 `//~` annotations.

## Dependencies

UI directives/features: `revisions: edition2021 edition2024`, `[edition2021] edition:2021`, `[edition2024] edition:2024`, `[feature(postfix_match)`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_semicolon.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

revision-specific edition behavior can change parsing, macro semantics, or panic formatting.

## Test/Build Signals

Important signals: revision matrix; edition-specific compile modes; 4 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_semicolon` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
