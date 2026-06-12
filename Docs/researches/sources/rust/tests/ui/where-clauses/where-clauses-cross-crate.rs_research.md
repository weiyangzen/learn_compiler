# Research: sources/rust/tests/ui/where-clauses/where-clauses-cross-crate.rs

## Purpose

`sources/rust/tests/ui/where-clauses/where-clauses-cross-crate.rs` is a Rust compiler UI-test source focused on where-clause parsing, normalization, placement, and obligation diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/where-clauses` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use where_clauses_xc::`
- extern crates: `extern crate where_clauses_xc;`
- functions: `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ run-pass`; `@ aux-build:where_clauses_xc.rs`.

## Dependencies

- `extern crate where_clauses_xc;`
- `use where_clauses_xc::{Equal, equal};`
- auxiliary crates from directives: `where_clauses_xc.rs`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/where-clauses`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `where-clause parsing, normalization, placement, and obligation diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to compile and execute successfully.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ run-pass`; `@ aux-build:where_clauses_xc.rs`.
- Auxiliary build dependency/directive present: `where_clauses_xc.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
