# Research: sources/rust/tests/ui/unsafe-binders/mismatch.rs

## Purpose

`sources/rust/tests/ui/unsafe-binders/mismatch.rs` is a rustc UI test focused on unsafe binder type checking, layout, and diagnostics. It provides negative diagnostic coverage for the source pattern named by `mismatch.rs`. The file-level comments state the scenario as: Currently, type inference doesn't flow backwards for unsafe binders. It could, perhaps, but that may cause even more surprising corners.

## Important APIs/Data Structures

Important declared items are `fn a`, `fn b`, `fn c`, `fn d`, `fn e`, `fn main`. Imports and external crate hooks are `std::unsafe_binder::{wrap_binder, unwrap_binder}`. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn a`, `fn b`, `fn c`, `fn d`, `fn e`, `fn main`. Inline `//~` annotations expect 5 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::unsafe_binder::{wrap_binder, unwrap_binder}`. Nightly feature gates appear in crate attributes: `unsafe_binders`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-binders/mismatch.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe binder type checking, layout, and diagnostics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=5. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-binders/mismatch.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
