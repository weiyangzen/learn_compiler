# Research: sources/rust/tests/ui/crate-loading/auxiliary/proc-macro.rs

## Purpose
This UI test provides crate loading UI coverage for proc macro. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn mac`.
- Notable attributes/features: `proc_macro`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: macro expansion path.
- As an auxiliary crate, control flow is usually reached indirectly when a sibling test imports its exported symbols.

## Dependencies
- `extern crate proc_macro`
- `use proc_macro::TokenStream`
- `#![crate_name = "reproduction"]`

## Integration points
- Acts as an auxiliary crate consumed by sibling UI tests through `aux-build` or `extern crate` metadata.
- Exercises crate resolution, linker metadata, target library lookup, or proc-macro loading.

## Risks
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
