# Research: sources/rust-clippy/tests/ui/floating_point_powi.rs

## Purpose
This UI test exercises `clippy::suboptimal_flops`, `clippy::unnecessary_cast` coverage for floating point powi scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::suboptimal_flops, clippy::unnecessary_cast
- Functions: main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::suboptimal_flops)]; #![allow(clippy::unnecessary_cast)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::suboptimal_flops, clippy::unnecessary_cast, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 46 lines, 1213 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::suboptimal_flops)]; #![allow(clippy::unnecessary_cast)].
- Inline comments mark expected behavior, including: Cases where the lint shouldn't be applied.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
