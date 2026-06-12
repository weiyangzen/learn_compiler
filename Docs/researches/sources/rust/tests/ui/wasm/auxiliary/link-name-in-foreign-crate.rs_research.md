# Research: sources/rust/tests/ui/wasm/auxiliary/link-name-in-foreign-crate.rs

## Purpose

`sources/rust/tests/ui/wasm/auxiliary/link-name-in-foreign-crate.rs` is a Rust compiler UI-test source focused on WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics. It is an auxiliary crate consumed by neighboring UI tests rather than a standalone diagnostic case. The source anchors one regression or behavior check under `sources/rust/tests/ui/wasm/auxiliary` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![no_std]`
- functions: `pub fn close`

## Control Flow

- The file is primarily declarative: the compiler parses the items, applies attributes/directives, and compares emitted diagnostics or pass/fail status to expectations.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wasm/auxiliary`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Downstream tests depend on the exported names and stability surface, so changing visibility or crate metadata can break cross-crate cases.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
