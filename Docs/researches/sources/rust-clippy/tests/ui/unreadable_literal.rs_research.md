# Research: sources/rust-clippy/tests/ui/unreadable_literal.rs

## Purpose

This UI test targets `clippy::unreadable_literal` for numeric literals missing separators, across binary, octal, hex, decimal, floating-point, tuple structs, and macro cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::unreadable_literal`. Functions: `main`. Structs: `Foo`, `Bar`. Macros: `foo`, `bar`.

## Control Flow

`main` drives the primary positive and negative examples; macros `foo`, `bar` create expansion-boundary cases. Expected diagnostics are encoded with 10 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unreadable_literal.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 10 expected diagnostic annotations. Most common expected diagnostics: `unreadable_literal` (10). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
