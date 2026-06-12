# Research: sources/rust/tests/ui/unsafe-binders/moves.rs

## Purpose

`sources/rust/tests/ui/unsafe-binders/moves.rs` is a rustc UI test focused on unsafe binder type checking, layout, and diagnostics. It provides negative diagnostic coverage for the source pattern named by `moves.rs`. The file-level comments state the scenario as: ^ NOT a problem, since the moves are disjoint.

## Important APIs/Data Structures

Important declared items are `struct NotCopyInner`, `type NotCopy`, `fn use_after_wrap`, `fn move_out_of_wrap`, `fn not_conflicting`, `fn main`. Imports and external crate hooks are `std::mem::{ManuallyDrop, drop}`, `std::unsafe_binder::{unwrap_binder, wrap_binder}`. The source also exercises `unsafe operations`, ``ManuallyDrop``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct NotCopyInner`, `type NotCopy`, `fn use_after_wrap`, `fn move_out_of_wrap`, `fn not_conflicting`, `fn main`. 3 explicit unsafe block(s) mark operations whose checking is part of the scenario. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::mem::{ManuallyDrop, drop}`, `std::unsafe_binder::{unwrap_binder, wrap_binder}`. Nightly feature gates appear in crate attributes: `unsafe_binders`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-binders/moves.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe binder type checking, layout, and diagnostics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-binders/moves.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
