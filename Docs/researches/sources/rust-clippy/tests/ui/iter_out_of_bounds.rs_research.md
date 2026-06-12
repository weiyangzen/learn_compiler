# Research: sources/rust-clippy/tests/ui/iter_out_of_bounds.rs

## Purpose
This UI test exercises `clippy::iter_out_of_bounds`, `clippy::useless_vec`, `clippy::never_loop`, `clippy::needless_borrow` coverage for iter out of bounds scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::iter_out_of_bounds, clippy::useless_vec, clippy::never_loop, clippy::needless_borrow
- Functions: opaque_empty_iter, main
- API families used: iterator adapters, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![deny(clippy::iter_out_of_bounds)]; #![allow(clippy::useless_vec)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_out_of_bounds, clippy::useless_vec, clippy::never_loop, clippy::needless_borrow, allowing the harness to run the focused scenario without external setup.

## Risks
- Bounds reasoning is central; false positives can turn safe idioms or macro-generated code into noisy diagnostics.

## Test/Build Signals
- Source size: 72 lines, 1599 bytes.
- Lint levels are declared with crate attributes, including #![deny(clippy::iter_out_of_bounds)]; #![allow(clippy::useless_vec)].
- Inline comments mark expected behavior, including: Should not lint; ok, not out of bounds.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
