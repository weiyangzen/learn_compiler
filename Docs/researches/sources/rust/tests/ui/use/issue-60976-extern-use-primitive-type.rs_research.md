# Research: sources/rust/tests/ui/use/issue-60976-extern-use-primitive-type.rs

## Purpose

`sources/rust/tests/ui/use/issue-60976-extern-use-primitive-type.rs` is a Rust compiler UI-test source focused on `use` resolution, imports, namespacing, and move/use diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/use` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- extern crates: `extern crate extern_use_primitive_type_lib;`
- functions: `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Test directives steer the compiletest harness: `@ check-pass`; `@ aux-build:extern-use-primitive-type-lib.rs`.

## Dependencies

- `extern crate extern_use_primitive_type_lib;`
- auxiliary crates from directives: `extern-use-primitive-type-lib.rs`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/use`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the ``use` resolution, imports, namespacing, and move/use diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- The test is expected to pass compiler checking without codegen execution.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ check-pass`; `@ aux-build:extern-use-primitive-type-lib.rs`.
- Auxiliary build dependency/directive present: `extern-use-primitive-type-lib.rs`.
- Absence of inline error annotations suggests pass/build behavior or external stderr expectations drive validation.
