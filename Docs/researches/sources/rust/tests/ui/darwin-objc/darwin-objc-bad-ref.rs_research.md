# Research: sources/rust/tests/ui/darwin-objc/darwin-objc-bad-ref.rs

## Purpose
This UI test provides Darwin Objective-C UI coverage for darwin objc bad ref. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn class_ref`, `fn class_ref_static`, `fn selector_ref`, `fn selector_ref_static`, `fn main`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `negative UI diagnostics` with 4 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::os::darwin::objc`
- `#![feature(darwin_objc)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises target-specific Objective-C ABI validation for Apple platforms.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 4 marker(s), including ~^ ERROR cannot return reference to temporary value [E0515]; ~^ ERROR cannot return reference to temporary value [E0515]; ~^ ERROR cannot return reference to temporary value [E0515]; ~^ ERROR cannot return reference to temporary value [E0515].
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
