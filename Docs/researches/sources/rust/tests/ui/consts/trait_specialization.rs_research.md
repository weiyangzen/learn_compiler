# Research: sources/rust/tests/ui/consts/trait_specialization.rs

## Purpose
This UI test provides const/CTFE UI coverage for trait specialization. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn method`, `fn const_bool`, `fn const_str`, `fn run_method`, `fn exit_if_not_eq`, `fn main`, `struct TypeA`, `struct TypeB`, `trait Marker`, `trait SpecializedTrait`, `static/const CONST_BOOL`, `static/const CONST_STR`, `impl <T> SpecializedTrait for T`, `impl <T: Marker> SpecializedTrait for T`, `impl Marker for TypeA`.
- Notable attributes/features: `inline(always)`, `inline(never)`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(specialization)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- The main risk is silent drift in compiler UI behavior if directives or expected diagnostics stop matching the source intent.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
