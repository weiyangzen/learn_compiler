# Research: sources/rust-clippy/tests/ui/unit_hash.rs

## Purpose

This UI test checks `clippy::unit_hash` when hashing `()` directly, via a unit-valued binding, and as the result of a function call inside match branches.

## Important APIs/Data Structures

Primary lint surface: `clippy::unit_hash`, `clippy::let_unit_value`, `clippy::unit_arg`. Functions: `do_nothing`, `main`. Enums: `Foo`. Imports and extern crates include `std::collections::hash_map::DefaultHasher`, `std::hash::Hash`.

## Control Flow

`main` drives the primary positive and negative examples; match expressions cover branch-sensitive diagnostics. Expected diagnostics are encoded with 3 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::collections::hash_map::DefaultHasher`, `std::hash::Hash`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unit_hash.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 3 expected diagnostic annotations. Most common expected diagnostics: `unit_hash` (3). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
