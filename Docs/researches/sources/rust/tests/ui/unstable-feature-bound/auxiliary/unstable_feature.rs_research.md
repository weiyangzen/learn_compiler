# Research: sources/rust/tests/ui/unstable-feature-bound/auxiliary/unstable_feature.rs

## Purpose

`sources/rust/tests/ui/unstable-feature-bound/auxiliary/unstable_feature.rs` is a Rust compiler UI-test source focused on unstable feature-bound gating, stability attributes, and cross-crate symbol requirements. It is an auxiliary crate consumed by neighboring UI tests rather than a standalone diagnostic case. The source anchors one regression or behavior check under `sources/rust/tests/ui/unstable-feature-bound/auxiliary` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![allow(internal_features)]`, `#![feature(staged_api)]`, `#![stable(feature`
- traits: `pub trait Foo`
- structs: `pub struct Bar`, `pub struct Moo`
- impl blocks: `impl Foo for Bar`, `impl Foo for Moo`
- functions: `fn foo`, `fn foo`, `fn foo`

## Control Flow

- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Trait definitions establish associated items, bounds, or method surfaces used by the test body and diagnostics.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/unstable-feature-bound/auxiliary`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `unstable feature-bound gating, stability attributes, and cross-crate symbol requirements` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Downstream tests depend on the exported names and stability surface, so changing visibility or crate metadata can break cross-crate cases.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
