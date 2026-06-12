# Research: sources/rust/tests/ui/consts/array-literal-index-oob.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `array literal index oob`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`; `//@ no-pass-override (test emits codegen-time warnings and verifies that they are not errors)`; `#![warn(unconditional_panic)]`; `//~^ WARN operation will panic`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
