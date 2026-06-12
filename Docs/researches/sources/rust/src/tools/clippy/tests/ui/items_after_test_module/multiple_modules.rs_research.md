# Research: sources/rust/src/tools/clippy/tests/ui/items_after_test_module/multiple_modules.rs

## Purpose
This Clippy UI test fixture exercises items declared after test modules in different module layouts (multiple_modules scenario). It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Callable entry points and helpers include `f`, `g`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- The fixture is organized around helper functions rather than runtime behavior; compiling the function bodies is enough to exercise the lint.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- There are no obvious inline diagnostic markers in this file; expected behavior is likely represented by the generated stderr/stdout baseline or by successful compilation directives.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 13 lines, 11 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is successful compiletest execution with any expected diagnostics for this fixture.
- Absence of inline annotations means reviewers should inspect the corresponding stderr baseline when validating changes.
