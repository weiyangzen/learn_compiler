# Research: sources/rust-clippy/tests/ui/unnecessary_os_str_debug_formatting.rs

## Purpose

This UI test targets unnecessary debug formatting for `OsStr` and `OsString`, preferring display-like lossy string conversions where appropriate.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_debug_formatting`, `clippy::uninlined_format_args`, `clippy::msrv`. Functions: `main`, `msrv_1_86`, `msrv_1_87`. Imports and extern crates include `std::ffi::{OsStr, OsString}`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 7 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::ffi::{OsStr, OsString}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_os_str_debug_formatting.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 7 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_debug_formatting` (7). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
