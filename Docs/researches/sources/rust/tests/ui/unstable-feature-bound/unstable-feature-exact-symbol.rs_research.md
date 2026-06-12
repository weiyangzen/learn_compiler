# Research: sources/rust/tests/ui/unstable-feature-bound/unstable-feature-exact-symbol.rs

## Purpose

`sources/rust/tests/ui/unstable-feature-bound/unstable-feature-exact-symbol.rs` is a Rust compiler UI-test source focused on unstable feature-bound gating, stability attributes, and cross-crate symbol requirements. The source anchors one regression or behavior check under `sources/rust/tests/ui/unstable-feature-bound` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![allow(internal_features)]`, `#![feature(staged_api)]`, `#![allow(dead_code)]`, `#![unstable(feature`
- traits: `pub trait Foo`, `pub trait Moo`
- structs: `pub struct Bar`
- impl blocks: `impl Foo for Bar`, `impl Moo for Bar`
- functions: `fn foo`, `fn moo`, `fn foo`, `fn moo`, `fn bar`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Trait definitions establish associated items, bounds, or method surfaces used by the test body and diagnostics.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.
- Test directives steer the compiletest harness: `@ revisions: pass fail`; `@[pass] check-pass`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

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
- Source directives observed: `@ revisions: pass fail`; `@[pass] check-pass`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
