# Research: sources/rust/tests/ui/unstable-feature-bound/unstable-feature-cross-crate-exact-symbol.rs

## Purpose

`sources/rust/tests/ui/unstable-feature-bound/unstable-feature-cross-crate-exact-symbol.rs` is a Rust compiler UI-test source focused on unstable feature-bound gating, stability attributes, and cross-crate symbol requirements. The source anchors one regression or behavior check under `sources/rust/tests/ui/unstable-feature-bound` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![cfg_attr(pass, feature(feat_bar, feat_moo))]`, `#![cfg_attr(fail, feature(feat_bar))]`
- uses/imports: `use unstable_feature::`
- extern crates: `extern crate unstable_feature;`
- functions: `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ aux-build:unstable_feature.rs`; `@ revisions: pass fail`; `@[pass] check-pass`.

## Dependencies

- `extern crate unstable_feature;`
- `use unstable_feature::{Foo, Bar, Moo};`
- auxiliary crates from directives: `unstable_feature.rs`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/unstable-feature-bound`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `unstable feature-bound gating, stability attributes, and cross-crate symbol requirements` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- The test is expected to pass compiler checking without codegen execution.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `pass fail`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ aux-build:unstable_feature.rs`; `@ revisions: pass fail`; `@[pass] check-pass`.
- Auxiliary build dependency/directive present: `unstable_feature.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
