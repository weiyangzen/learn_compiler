# Research: sources/rust/tests/ui/wf/wf-in-where-clause-static.rs

## Purpose

`sources/rust/tests/ui/wf/wf-in-where-clause-static.rs` is a Rust compiler UI-test source focused on well-formedness checking for types, signatures, predicates, and associated items. The source anchors one regression or behavior check under `sources/rust/tests/ui/wf` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use std::fmt::Display;`
- traits: `trait Static`
- impl blocks: `impl<T> Static for &'static T`
- functions: `fn foo`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Trait definitions establish associated items, bounds, or method surfaces used by the test body and diagnostics.
- Test directives steer the compiletest harness: `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`.

## Dependencies

- `use std::fmt::Display;`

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
- Source directives observed: `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
