# Research: sources/rust/tests/ui/typeck/typeck-default-trait-impl-cross-crate-coherence.rs

## Purpose

`sources/rust/tests/ui/typeck/typeck-default-trait-impl-cross-crate-coherence.rs` is a rustc UI test focused on type checking and diagnostic recovery. It provides negative diagnostic coverage for the source pattern named by `typeck-default-trait-impl-cross-crate-coherence.rs`. The file-level comments state the scenario as: Test that we do not consider associated types to be sendable without some applicable trait bound (and we don't ICE).

## Important APIs/Data Structures

Important declared items are `struct A`, `impl DefaultedTrait for (A,) {} //~ ERROR E0117`, `struct B`, `impl !DefaultedTrait for (B,) {} //~ ERROR E0117`, `struct C`, `struct D`, `impl DefaultedTrait for Box<C> {} //~ ERROR E0321`, `impl DefaultedTrait for lib::Something<C> {} //~ ERROR E0117`, `impl DefaultedTrait for D<C> {} // OK`, `fn main`. Imports and external crate hooks are `extern crate tdticc_coherence_lib`, `lib::DefaultedTrait`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct A`, `impl DefaultedTrait for (A,) {} //~ ERROR E0117`, `struct B`, `impl !DefaultedTrait for (B,) {} //~ ERROR E0117`, `struct C`, `struct D`, plus 4 more. Inline `//~` annotations expect 4 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build:tdticc_coherence_lib.rs`. Source-level dependencies include `extern crate tdticc_coherence_lib`, `lib::DefaultedTrait`. Nightly feature gates appear in crate attributes: `negative_impls`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/typeck-default-trait-impl-cross-crate-coherence.rs`. Compiletest reads the directives (`aux-build:tdticc_coherence_lib.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `aux-build:tdticc_coherence_lib.rs`. Inline diagnostic markers: error=4. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/typeck-default-trait-impl-cross-crate-coherence.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
