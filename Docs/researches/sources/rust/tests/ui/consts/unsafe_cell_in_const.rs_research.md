# Research: sources/rust/tests/ui/consts/unsafe_cell_in_const.rs

## Purpose
This UI test provides const/CTFE UI coverage for unsafe cell in const. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`, `trait Trait`, `static/const X1`, `static/const X2`, `static/const X3`, `impl Trait for [i32; 0]`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, unsafe operation path, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::cell::UnsafeCell`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
