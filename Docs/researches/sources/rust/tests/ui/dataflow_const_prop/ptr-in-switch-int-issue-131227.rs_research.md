# Research: sources/rust/tests/ui/dataflow_const_prop/ptr-in-switch-int-issue-131227.rs

## Purpose
This UI test provides dataflow const-prop UI coverage for ptr in switch int issue 131227. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn myfunc`, `static/const mut`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: match/branching behavior, unsafe operation path, const/static evaluation path.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `#![crate_type = "lib"]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
