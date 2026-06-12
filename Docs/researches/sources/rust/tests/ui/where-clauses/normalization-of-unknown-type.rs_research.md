# Research: sources/rust/tests/ui/where-clauses/normalization-of-unknown-type.rs

## Purpose

`sources/rust/tests/ui/where-clauses/normalization-of-unknown-type.rs` is a Rust compiler UI-test source focused on where-clause parsing, normalization, placement, and obligation diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/where-clauses` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- traits: `trait Filter`
- structs: `struct AndThen`
- impl blocks: `impl Filter for AndThen where Foo: Filter, //~ ERROR: cannot find type `Foo``
- functions: `async fn create_task`, `async fn bind`, `fn documentation_filter`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Trait definitions establish associated items, bounds, or method surfaces used by the test body and diagnostics.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.
- Test directives steer the compiletest harness: `@ edition:2021`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/where-clauses`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `where-clause parsing, normalization, placement, and obligation diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 1 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `2021`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ edition:2021`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
