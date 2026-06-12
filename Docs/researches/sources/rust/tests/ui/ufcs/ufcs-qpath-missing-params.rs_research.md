# Research: sources/rust/tests/ui/ufcs/ufcs-qpath-missing-params.rs

## Purpose

`sources/rust/tests/ui/ufcs/ufcs-qpath-missing-params.rs` is a rustc UI test focused on UFCS path resolution and explicit receiver handling. It provides negative diagnostic coverage for the source pattern named by `ufcs-qpath-missing-params.rs`.

## Important APIs/Data Structures

Important declared items are `trait IntoCow`, `fn into_cow`, `fn into_cow`, `fn main`. Imports and external crate hooks are `std::borrow::Cow`. The source also exercises ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait IntoCow`, `fn into_cow`, `fn into_cow`, `fn main`. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::borrow::Cow`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/ufcs/ufcs-qpath-missing-params.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for UFCS path resolution and explicit receiver handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/ufcs/ufcs-qpath-missing-params.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
