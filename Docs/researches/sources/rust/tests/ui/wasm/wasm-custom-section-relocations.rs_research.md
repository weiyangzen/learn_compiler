# Research: sources/rust/tests/ui/wasm/wasm-custom-section-relocations.rs

## Purpose

`sources/rust/tests/ui/wasm/wasm-custom-section-relocations.rs` is a Rust compiler UI-test source focused on WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/wasm` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- functions: `fn main`
- consts/statics: `pub static A`, `pub static B`, `pub static C`, `pub static D`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ only-wasm32`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wasm`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `WebAssembly target behavior, attributes, linking, and wasm-specific diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 2 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ only-wasm32`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
