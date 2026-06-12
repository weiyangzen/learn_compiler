# Research: sources/rust-clippy/tests/ui/unnecessary_find_map.rs

## Purpose

This UI test targets `clippy::unnecessary_find_map`, covering `find_map` closures reducible to `find` or `map` and edge cases involving `then_some` or type-changing `None`.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_find_map`, `clippy::unnecessary_find_map`, `clippy::unnecessary_find_map`, `clippy::unnecessary_find_map` and related diagnostics. Functions: `main`, `find_map_none_changes_item_type`, `issue11260`.

## Control Flow

`main` drives the primary positive and negative examples; match expressions cover branch-sensitive diagnostics. Expected diagnostics are encoded with 5 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_find_map.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 5 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_find_map` (5). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
