# Research: sources/rust/tests/ui/unop/unop-move-semantics.rs

## Purpose

`sources/rust/tests/ui/unop/unop-move-semantics.rs` is a rustc UI test focused on unary operator type checking and move semantics. It provides negative diagnostic coverage for the source pattern named by `unop-move-semantics.rs`. The file-level comments state the scenario as: Test that move restrictions are enforced on overloaded unary operations

## Important APIs/Data Structures

Important declared items are `fn move_then_borrow`, `fn move_borrowed`, `fn illegal_dereference`, `fn main`, `fn use_mut`, `fn use_imm`. Imports and external crate hooks are `std::ops::Not`. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn move_then_borrow`, `fn move_borrowed`, `fn illegal_dereference`, `fn main`, `fn use_mut`, `fn use_imm`. Inline `//~` annotations expect 5 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::ops::Not`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unop/unop-move-semantics.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unary operator type checking and move semantics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=5. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unop/unop-move-semantics.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
