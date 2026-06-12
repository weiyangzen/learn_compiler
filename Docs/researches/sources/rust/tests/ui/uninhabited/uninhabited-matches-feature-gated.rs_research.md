# Research: sources/rust/tests/ui/uninhabited/uninhabited-matches-feature-gated.rs

## Purpose

`sources/rust/tests/ui/uninhabited/uninhabited-matches-feature-gated.rs` is a rustc UI test focused on uninhabited type analysis, reachability, and pattern usefulness. It provides negative diagnostic coverage for the source pattern named by `uninhabited-matches-feature-gated.rs`. The file-level comments state the scenario as: This is pretty much instant UB. However, we have no choice -- we need to test matching on a reference to `&Void`; we cannot do anything other than just accept the fact that this is UB if `main` did run, but it doesn't; this test only checks that these are feature-gated.

## Important APIs/Data Structures

Important declared items are `enum Void`, `fn main`. Imports and external crate hooks are `std::mem::zeroed`. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `enum Void`, `fn main`. 5 explicit unsafe block(s) mark operations whose checking is part of the scenario. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::mem::zeroed`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/uninhabited/uninhabited-matches-feature-gated.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for uninhabited type analysis, reachability, and pattern usefulness.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/uninhabited/uninhabited-matches-feature-gated.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
