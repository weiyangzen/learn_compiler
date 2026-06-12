# Research: sources/rust-clippy/tests/ui/unit_return_expecting_ord.rs

## Purpose

This UI test exercises `clippy::unit_return_expecting_ord` in key-extraction APIs that require an ordered key but receive closures returning unit through statement blocks or explicit returns.

## Important APIs/Data Structures

Primary lint surface: `clippy::unit_return_expecting_ord`, `clippy::needless_return`, `clippy::unused_unit`, `clippy::useless_vec`. Functions: `double`, `unit`, `main`. Structs: `Struct`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 4 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unit_return_expecting_ord.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 4 expected diagnostic annotations. Most common expected diagnostics: `unit_return_expecting_ord` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
