# Research: sources/rust-clippy/tests/ui/unnecessary_self_imports.rs

## Purpose

This UI test covers `clippy::unnecessary_self_imports` for grouped imports containing redundant `self` entries.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_self_imports`. Functions: `main`. Imports and extern crates include `std::collections::hash_map::{self, *}`, `std::fs::{self as alias}`, `std::io::{self, Read}`, `std::rc::{self}`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::collections::hash_map::{self, *}`, `std::fs::{self as alias}`, `std::io::{self, Read}`, `std::rc::{self}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_self_imports.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 2 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_self_imports` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
