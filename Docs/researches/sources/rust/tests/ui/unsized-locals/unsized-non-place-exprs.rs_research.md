# Research: sources/rust/tests/ui/unsized-locals/unsized-non-place-exprs.rs

## Purpose

`sources/rust/tests/ui/unsized-locals/unsized-non-place-exprs.rs` is a rustc UI test focused on unsized locals, unsized parameters, and dynamically sized rvalue handling. It provides negative diagnostic coverage for the source pattern named by `unsized-non-place-exprs.rs`. The file-level comments state the scenario as: ! `#![feature(unsized_fn_params)]` lets you use unsized function parameters. In particular this ! is load bearing for `Box<dyn FnOnce()>: FnOnce()`. To do that, borrowck relaxes the requirement ! that certain places must be `Sized`. But in #142911 we removed alloca support, so these ! arguments cannot be put in temporaries (or ICE at codegen) That means when `unsized_fn_params` ! is enabled, we must explicitly check that unsized function arguments are place expressions. ! ! Also see tests/ui/unsized_locals/unsized-exprs-rpass.rs

## Important APIs/Data Structures

Important declared items are `fn foo`, `fn udrop`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `trait objects`, ``FnOnce``, ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn foo`, `fn udrop`, `fn main`. Inline `//~` annotations expect 6 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Nightly feature gates appear in crate attributes: `unsized_fn_params`, `unsized_fn_params`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized-locals/unsized-non-place-exprs.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsized locals, unsized parameters, and dynamically sized rvalue handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=6. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized-locals/unsized-non-place-exprs.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
