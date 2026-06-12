# Research: sources/rust/tests/ui/uninhabited/uninhabited-unstable-field.rs

## Purpose

`sources/rust/tests/ui/uninhabited/uninhabited-unstable-field.rs` is a rustc UI test focused on uninhabited type analysis, reachability, and pattern usefulness. It provides negative diagnostic coverage for the source pattern named by `uninhabited-unstable-field.rs`. The file-level comments state the scenario as: ! The field of `Pin` used to be public, which would cause `Pin<Void>` to be uninhabited. To remedy ! this, we temporarily made it so unstable fields are always considered inhabited. This has now ! been reverted, and this file ensures that we don't special-case unstable fields wrt ! inhabitedness anymore.

## Important APIs/Data Structures

Important declared items are `enum Void`, `fn demo`, `fn demo2`, `fn demo3`, `fn unstable_enum`, `fn main`. Imports and external crate hooks are `extern crate staged_api`, `staged_api::{Foo, MyCoroutineState}`. The source also exercises ``Pin` projections`, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `enum Void`, `fn demo`, `fn demo2`, `fn demo3`, `fn unstable_enum`, `fn main`. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build: staged-api.rs`. Source-level dependencies include `extern crate staged_api`, `staged_api::{Foo, MyCoroutineState}`. Nightly feature gates appear in crate attributes: `exhaustive_patterns`, `never_type`, `my_coro_state`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/uninhabited/uninhabited-unstable-field.rs`. Compiletest reads the directives (`aux-build: staged-api.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for uninhabited type analysis, reachability, and pattern usefulness.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `aux-build: staged-api.rs`. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/uninhabited/uninhabited-unstable-field.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
