# Research: sources/rust-clippy/tests/ui/unknown_attribute.rs

## Purpose

This compile-fail fixture verifies Clippy's diagnostic for an unknown `clippy::` attribute while allowing a known historical attribute spelling in the same item context.

## Important APIs/Data Structures

Primary lint surface: `clippy::unknown`, `clippy::cognitive_complexity`. Functions: `main`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 1 `//~` annotations.

## Dependencies

UI directives/features: `compile-flags: -Zdeduplicate-diagnostics=yes`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unknown_attribute.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: custom compile flags; 1 expected diagnostic annotations. Most common expected diagnostics: `usage` (1). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
