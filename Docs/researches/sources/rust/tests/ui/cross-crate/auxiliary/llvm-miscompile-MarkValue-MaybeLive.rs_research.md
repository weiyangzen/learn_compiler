# Research: sources/rust/tests/ui/cross-crate/auxiliary/llvm-miscompile-MarkValue-MaybeLive.rs

## Purpose
This UI test provides cross-crate UI coverage for llvm miscompile MarkValue MaybeLive. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn new`, `fn deref`, `fn drop`, `struct FatPtr`, `type Target`, `impl FatPtr`, `impl std::ops::Deref for FatPtr`, `impl std::ops::Drop for FatPtr`.
- Notable attributes/features: `inline`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: match/branching behavior, unsafe operation path.
- As an auxiliary crate, control flow is usually reached indirectly when a sibling test imports its exported symbols.

## Dependencies
- No explicit external crate, auxiliary build, or non-default harness dependency was detected in the listed source.

## Integration points
- Acts as an auxiliary crate consumed by sibling UI tests through `aux-build` or `extern crate` metadata.
- Exercises metadata serialization/deserialization and item visibility across crate boundaries.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
