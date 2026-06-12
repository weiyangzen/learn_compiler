# Research: sources/rust-clippy/tests/ui/unnecessary_path_debug_formatting.rs

## Purpose

This UI test targets unnecessary debug formatting for `Path` and `PathBuf`, preferring display-based formatting where suitable.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_debug_formatting`, `clippy::uninlined_format_args`. Functions: `deref`, `main`, `issue_14345`. Structs: `DerefPath`. Imports and extern crates include `std::ffi::{OsStr, OsString}`, `std::ops::Deref`, `std::path::{Path, PathBuf}`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::ffi::{OsStr, OsString}`, `std::ops::Deref`, `std::path::{Path, PathBuf}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_path_debug_formatting.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 9 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_debug_formatting` (9). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
