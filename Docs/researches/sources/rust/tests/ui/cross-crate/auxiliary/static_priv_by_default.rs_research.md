# Research: sources/rust/tests/ui/cross-crate/auxiliary/static_priv_by_default.rs

## Purpose
This UI test provides cross-crate UI coverage for static priv by default. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn foo`, `fn b`, `fn reexported_b`, `fn k`, `struct A`, `struct c`, `struct reexported_c`, `struct l`, `enum d`, `enum reexported_d`, `enum m`, `type e`, `type reexported_e`, `type n`, `static/const private`, `static/const public`, `static/const a`, `static/const reexported_a`.
- Notable attributes/features: none declared in this source.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: const/static evaluation path.
- As an auxiliary crate, control flow is usually reached indirectly when a sibling test imports its exported symbols.

## Dependencies
- `#![crate_type = "lib"]`

## Integration points
- Acts as an auxiliary crate consumed by sibling UI tests through `aux-build` or `extern crate` metadata.
- Exercises metadata serialization/deserialization and item visibility across crate boundaries.

## Risks
- The main risk is silent drift in compiler UI behavior if directives or expected diagnostics stop matching the source intent.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
