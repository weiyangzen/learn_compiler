# Research: sources/rust/tests/ui/consts/write-to-static-mut-in-static.rs

## Purpose
This UI test provides const/CTFE UI coverage for write to static mut in static. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`, `static/const mut`, `static/const D`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 3 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, unsafe operation path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 3 marker(s), including ~^ ERROR modifying a static's initial value; ~^ ERROR static that tried to access itself during initialization; ~^ ERROR static that tried to access itself during initialization.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
