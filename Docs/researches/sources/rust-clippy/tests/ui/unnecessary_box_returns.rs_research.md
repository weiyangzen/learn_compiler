# Research: sources/rust-clippy/tests/ui/unnecessary_box_returns.rs

## Purpose

This UI test targets `clippy::unnecessary_box_returns` on functions and trait declarations returning boxed values, with non-lint cases for trait impl obligations, dynamic dispatch, recursion, and large or unsized concerns.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_box_returns`. Functions: `baz`, `baz`, `baz`, `bxed_usize`, `_bxed_foo`, `bxed_foo`, `bxed_str`, `boxed_usize`, and 4 more. Structs: `Foo`, `Huge`, `HasHuge`. Traits: `Bar`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 4 `//~` annotations.

## Dependencies

UI directives/features: `no-rustfix`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_box_returns.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: rustfix disabled; 4 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_box_returns` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
