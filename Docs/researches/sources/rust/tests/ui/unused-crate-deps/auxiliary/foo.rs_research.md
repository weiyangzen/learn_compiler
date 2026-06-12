# Research: sources/rust/tests/ui/unused-crate-deps/auxiliary/foo.rs

## Purpose

`sources/rust/tests/ui/unused-crate-deps/auxiliary/foo.rs` is a Rust compiler UI-test source focused on the `unused_crate_dependencies` lint and crate-use accounting. It is an auxiliary crate consumed by neighboring UI tests rather than a standalone diagnostic case. The source anchors one regression or behavior check under `sources/rust/tests/ui/unused-crate-deps/auxiliary` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `pub use bar::BAR;`
- consts/statics: `pub const FOO`

## Control Flow

- Test directives steer the compiletest harness: `@ edition:2018`; `@ aux-crate:bar=bar.rs`.

## Dependencies

- `pub use bar::BAR;`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/unused-crate-deps/auxiliary`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `the `unused_crate_dependencies` lint and crate-use accounting` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Downstream tests depend on the exported names and stability surface, so changing visibility or crate metadata can break cross-crate cases.
- Compiler flags/revisions are part of the contract: `2018`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ edition:2018`; `@ aux-crate:bar=bar.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
