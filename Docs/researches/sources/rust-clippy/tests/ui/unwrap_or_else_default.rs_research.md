# Research: sources/rust-clippy/tests/ui/unwrap_or_else_default.rs

## Purpose

This UI test targets `clippy::unwrap_or_default`, covering `unwrap_or_else(Default::default)`, inherent `default` methods, enum constructors, and duplicate default-like names.

## Important APIs/Data Structures

Primary lint surface: `clippy::unwrap_or_default`, `clippy::unnecessary_wraps`, `clippy::unnecessary_literal_unwrap`. Functions: `unwrap_or_else_default`, `new`, `default`, `default`, `default`, `make`, `type_certainty`, `method_call_with_deref`, and 6 more. Structs: `Foo`, `HasDefaultAndDuplicate`, `S`. Enums: `Enum`. Imports and extern crates include `std::cell::RefCell`, `std::collections::HashMap`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 15 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::cell::RefCell`, `std::collections::HashMap`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unwrap_or_else_default.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 15 expected diagnostic annotations. Most common expected diagnostics: `unwrap_or_default` (15). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
