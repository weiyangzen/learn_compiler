# Research: sources/rust/tests/ui/wasm/wasm-bindgen-broken-error.rs

## Purpose

`sources/rust/tests/ui/wasm/wasm-bindgen-broken-error.rs` is a Rust compiler UI-test source focused on WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/wasm` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![crate_name`
- functions: `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ only-wasm32`; `@ revisions: v0_1_0 v0_2_87 v0_2_88 v0_3_0 v1_0_0`; `@[v0_1_0] check-fail`; `@[v0_1_0] rustc-env:CARGO_PKG_VERSION_MAJOR=0`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wasm`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- The test is expected to pass compiler checking without codegen execution.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `v0_1_0 v0_2_87 v0_2_88 v0_3_0 v1_0_0`; `CARGO_PKG_VERSION_MAJOR=0`; `CARGO_PKG_VERSION_MINOR=1`; `CARGO_PKG_VERSION_PATCH=0`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ only-wasm32`; `@ revisions: v0_1_0 v0_2_87 v0_2_88 v0_3_0 v1_0_0`; `@[v0_1_0] check-fail`; `@[v0_1_0] rustc-env:CARGO_PKG_VERSION_MAJOR=0`; `@[v0_1_0] rustc-env:CARGO_PKG_VERSION_MINOR=1`; `@[v0_1_0] rustc-env:CARGO_PKG_VERSION_PATCH=0`; `@[v0_2_87] check-fail`; `@[v0_2_87] rustc-env:CARGO_PKG_VERSION_MAJOR=0`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
