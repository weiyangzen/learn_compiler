# Research: sources/rust/src/tools/clippy/tests/ui/format_push_string_no_std.rs

## Purpose
This Clippy UI test fixture exercises using format! solely to append to an existing String. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The crate-level environment is restricted so the lint is checked without the normal standard-library surface. Source comments/directives highlight cases such as: TODO: recognize the already imported `fmt::Write`, and don't suggest importing it again.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::format_push_string`.
- Imports/modules used by the fixture: `extern crate alloc;`, `use alloc::format;`, `use alloc::string::String;`, `use core::fmt::Write;`.
- Callable entry points and helpers include `foo`.
- Notable macro calls include `format`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- The fixture is organized around helper functions rather than runtime behavior; compiling the function bodies is enough to exercise the lint.

## Dependencies
- The fixture uses `no_std`, so it depends only on core/alloc-compatible APIs made available in the file.
- Direct dependency surface from imports/modules: `extern crate alloc`, `alloc::format`, `alloc::string::String`, `core::fmt::Write`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (1 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Library availability is deliberately constrained; adding standard-library assumptions would weaken the test.

## Test/Build Signals
- Source size: 15 lines, 11 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::format_push_string`.
- Inline annotations provide 1 local diagnostic expectations for stderr comparison.
