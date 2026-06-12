# Research: sources/rust/tests/ui/wasm/wasm-stable-target-features.rs

## Purpose

`sources/rust/tests/ui/wasm/wasm-stable-target-features.rs` is a Rust compiler UI-test source focused on WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/wasm` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- functions: `fn foo1`, `fn foo2`, `fn foo3`, `fn foo4`, `fn foo5`, `fn foo6`, `fn foo7`, `fn foo8`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ only-wasm32`; `@ build-pass`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wasm`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to build successfully.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ only-wasm32`; `@ build-pass`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
