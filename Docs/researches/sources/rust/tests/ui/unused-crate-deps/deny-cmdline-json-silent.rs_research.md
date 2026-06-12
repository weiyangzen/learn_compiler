# Research: sources/rust/tests/ui/unused-crate-deps/deny-cmdline-json-silent.rs

## Purpose

`sources/rust/tests/ui/unused-crate-deps/deny-cmdline-json-silent.rs` is a Rust compiler UI-test source focused on the `unused_crate_dependencies` lint and crate-use accounting. The source anchors one regression or behavior check under `sources/rust/tests/ui/unused-crate-deps` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- functions: `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ edition:2018`; `@ check-pass`; `@ compile-flags: -Dunused-crate-dependencies --json unused-externs-silent --error-format=json`; `@ aux-crate:bar=bar.rs`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/unused-crate-deps`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `the `unused_crate_dependencies` lint and crate-use accounting` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to pass compiler checking without codegen execution.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `2018`; `-Dunused-crate-dependencies --json unused-externs-silent --error-format=json`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ edition:2018`; `@ check-pass`; `@ compile-flags: -Dunused-crate-dependencies --json unused-externs-silent --error-format=json`; `@ aux-crate:bar=bar.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
