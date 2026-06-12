# Research: sources/rust-clippy/tests/ui/unnecessary_get_then_check.rs

## Purpose

This UI test covers `clippy::unnecessary_get_then_check` for map and set `get(...).is_some()` or `is_none()` patterns that should become `contains_key` or `contains`.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_get_then_check`. Functions: `main`. Imports and extern crates include `std::collections::{BTreeMap, BTreeSet, HashMap, HashSet}`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 10 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::collections::{BTreeMap, BTreeSet, HashMap, HashSet}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_get_then_check.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 10 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_get_then_check` (10). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
