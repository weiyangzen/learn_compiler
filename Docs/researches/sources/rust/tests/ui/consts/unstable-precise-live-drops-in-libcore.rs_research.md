# Research: sources/rust/tests/ui/consts/unstable-precise-live-drops-in-libcore.rs

## Purpose
This UI test provides const/CTFE UI coverage for unstable precise live drops in libcore. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn unwrap`, `fn main`, `enum Either`, `static/const fn`, `impl Either<T, T>`.
- Notable attributes/features: `stable(feature = "rust1", since = "1.0.0")`, `rustc_const_unstable(feature = "foo", issue = "none")`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![stable(feature = "core", since = "1.6.0")]`
- `#![feature(staged_api)]`
- `#![feature(const_precise_live_drops)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises const checking, CTFE, promotion, or static initialization paths in rustc.

## Risks
- The main risk is silent drift in compiler UI behavior if directives or expected diagnostics stop matching the source intent.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
