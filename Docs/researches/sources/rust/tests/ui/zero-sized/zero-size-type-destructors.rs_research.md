# Research: sources/rust/tests/ui/zero-sized/zero-size-type-destructors.rs

## Purpose

`sources/rust/tests/ui/zero-sized/zero-size-type-destructors.rs` is a Rust compiler UI-test source focused on zero-sized type runtime behavior, collections, and destructor semantics. The source anchors one regression or behavior check under `sources/rust/tests/ui/zero-sized` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- crate attributes: `#![allow(non_upper_case_globals)]`
- structs: `struct Foo`
- impl blocks: `impl Drop for Foo`
- functions: `pub fn foo`, `fn drop`, `pub fn main`
- consts/statics: `static mut`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.
- Test directives steer the compiletest harness: `@ run-pass`.

## Dependencies

- The test depends only on compiler built-ins, the standard/prelude surface, and compiletest metadata in this source file.

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/zero-sized`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `zero-sized type runtime behavior, collections, and destructor semantics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to compile and execute successfully.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ run-pass`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
