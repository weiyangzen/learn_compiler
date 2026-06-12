# Research: sources/rust/tests/ui/unstable-feature-bound/unstable_impl_method_selection.rs

## Purpose

`sources/rust/tests/ui/unstable-feature-bound/unstable_impl_method_selection.rs` is a Rust compiler UI-test source focused on unstable feature-bound gating, stability attributes, and cross-crate symbol requirements. The source anchors one regression or behavior check under `sources/rust/tests/ui/unstable-feature-bound` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use aux::Trait;`
- extern crates: `extern crate unstable_impl_method_selection_aux as aux;`
- functions: `fn bar`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ aux-build:unstable_impl_method_selection_aux.rs`.

## Dependencies

- `extern crate unstable_impl_method_selection_aux as aux;`
- `use aux::Trait;`
- auxiliary crates from directives: `unstable_impl_method_selection_aux.rs`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/unstable-feature-bound`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `unstable feature-bound gating, stability attributes, and cross-crate symbol requirements` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 1 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ aux-build:unstable_impl_method_selection_aux.rs`.
- Auxiliary build dependency/directive present: `unstable_impl_method_selection_aux.rs`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
