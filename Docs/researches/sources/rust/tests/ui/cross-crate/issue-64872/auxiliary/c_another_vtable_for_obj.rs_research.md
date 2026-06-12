# Research: sources/rust/tests/ui/cross-crate/issue-64872/auxiliary/c_another_vtable_for_obj.rs

## Purpose
This UI test provides cross-crate UI coverage for c another vtable for obj. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn another_dyn_debug`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: trait resolution path.
- As an auxiliary crate, control flow is usually reached indirectly when a sibling test imports its exported symbols.

## Dependencies
- `extern crate b_reexport_obj`
- `use b_reexport_obj::Object`
- `#![crate_type="rlib"]`

## Integration points
- Acts as an auxiliary crate consumed by sibling UI tests through `aux-build` or `extern crate` metadata.
- Exercises metadata serialization/deserialization and item visibility across crate boundaries.

## Risks
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
