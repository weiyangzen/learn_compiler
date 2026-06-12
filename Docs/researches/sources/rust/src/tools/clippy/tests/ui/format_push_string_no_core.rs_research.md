# Research: sources/rust/src/tools/clippy/tests/ui/format_push_string_no_core.rs

## Purpose
This Clippy UI test fixture exercises using format! solely to append to an existing String. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The crate-level environment is restricted so the lint is checked without the normal standard-library surface. Source comments/directives highlight cases such as: can't suggest even `core::fmt::Write` because of `#![no_core]`.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::format_push_string`.
- Imports/modules used by the fixture: `extern crate alloc;`, `use alloc::format;`, `use alloc::string::String;`.
- Callable entry points and helpers include `foo`.
- Notable macro calls include `format`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- The fixture is organized around helper functions rather than runtime behavior; compiling the function bodies is enough to exercise the lint.

## Dependencies
- The fixture is built in a `no_core` style environment, making lang items or custom declarations part of the dependency story.
- Direct dependency surface from imports/modules: `extern crate alloc`, `alloc::format`, `alloc::string::String`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- There are no obvious inline diagnostic markers in this file; expected behavior is likely represented by the generated stderr/stdout baseline or by successful compilation directives.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Library availability is deliberately constrained; adding standard-library assumptions would weaken the test.

## Test/Build Signals
- Source size: 15 lines, 12 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::format_push_string`.
- Absence of inline annotations means reviewers should inspect the corresponding stderr baseline when validating changes.
