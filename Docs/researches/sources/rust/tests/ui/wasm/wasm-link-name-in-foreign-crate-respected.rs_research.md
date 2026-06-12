# Research: sources/rust/tests/ui/wasm/wasm-link-name-in-foreign-crate-respected.rs

## Purpose

`sources/rust/tests/ui/wasm/wasm-link-name-in-foreign-crate-respected.rs` is a Rust compiler UI-test source focused on WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/wasm` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- extern crates: `extern crate link_name_in_foreign_crate;`
- functions: `pub extern "C" fn foo`

## Control Flow

- Test directives steer the compiletest harness: `@ only-wasm32`; `@ aux-build:link-name-in-foreign-crate.rs`; `@ compile-flags: --crate-type cdylib`; `@ build-pass`.

## Dependencies

- `extern crate link_name_in_foreign_crate;`
- auxiliary crates from directives: `link-name-in-foreign-crate.rs`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wasm`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to build successfully.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `--crate-type cdylib`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ only-wasm32`; `@ aux-build:link-name-in-foreign-crate.rs`; `@ compile-flags: --crate-type cdylib`; `@ build-pass`; `@ no-prefer-dynamic`.
- Auxiliary build dependency/directive present: `link-name-in-foreign-crate.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
