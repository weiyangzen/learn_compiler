# Research: sources/rust/tests/ui/unstable-feature-bound/auxiliary/unstable_impl_codegen_aux2.rs

## Purpose

`sources/rust/tests/ui/unstable-feature-bound/auxiliary/unstable_impl_codegen_aux2.rs` is a Rust compiler UI-test source focused on unstable feature-bound gating, stability attributes, and cross-crate symbol requirements. It is an auxiliary crate consumed by neighboring UI tests rather than a standalone diagnostic case. The source anchors one regression or behavior check under `sources/rust/tests/ui/unstable-feature-bound/auxiliary` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![feature(foo)]`
- uses/imports: `use aux::Trait;`
- extern crates: `extern crate unstable_impl_codegen_aux1 as aux;`
- functions: `pub fn foo`

## Control Flow

- Test directives steer the compiletest harness: `@ aux-build:unstable_impl_codegen_aux1.rs`.

## Dependencies

- `extern crate unstable_impl_codegen_aux1 as aux;`
- `use aux::Trait;`
- auxiliary crates from directives: `unstable_impl_codegen_aux1.rs`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/unstable-feature-bound/auxiliary`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `unstable feature-bound gating, stability attributes, and cross-crate symbol requirements` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Downstream tests depend on the exported names and stability surface, so changing visibility or crate metadata can break cross-crate cases.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ aux-build:unstable_impl_codegen_aux1.rs`.
- Auxiliary build dependency/directive present: `unstable_impl_codegen_aux1.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
