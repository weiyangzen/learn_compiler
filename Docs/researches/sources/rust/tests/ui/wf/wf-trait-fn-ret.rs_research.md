# Research: sources/rust/tests/ui/wf/wf-trait-fn-ret.rs

## Purpose

`sources/rust/tests/ui/wf/wf-trait-fn-ret.rs` is a Rust compiler UI-test source focused on well-formedness checking for types, signatures, predicates, and associated items. The source anchors one regression or behavior check under `sources/rust/tests/ui/wf` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![feature(rustc_attrs)]`, `#![allow(dead_code)]`, `#![allow(unused_variables)]`
- traits: `trait Foo`
- structs: `struct Bar`
- functions: `fn bar`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait definitions establish associated items, bounds, or method surfaces used by the test body and diagnostics.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.
- Test directives steer the compiletest harness: `@ revisions: current next`; `@[next] compile-flags: -Znext-solver`; `@ ignore-compare-mode-next-solver (explicit revisions)`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wf`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `well-formedness checking for types, signatures, predicates, and associated items` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 1 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `current next`; `-Znext-solver`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ revisions: current next`; `@[next] compile-flags: -Znext-solver`; `@ ignore-compare-mode-next-solver (explicit revisions)`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
