# Research: sources/rust/tests/ui/darwin-objc/darwin-objc-class.rs

## Purpose
This UI test provides Darwin Objective-C UI coverage for darwin objc class. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn objc_lookUpClass`, `fn get_object_class`, `fn lookup_object_class`, `fn get_string_class`, `fn lookup_string_class`, `fn main`.
- Notable attributes/features: `link(name = "Foundation", kind = "framework")`, `link(name = "objc")`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, unsafe operation path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::ffi::c_char`
- `use std::os::darwin::objc`
- `#![feature(darwin_objc)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises target-specific Objective-C ABI validation for Apple platforms.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
