# Research: sources/rust-clippy/tests/ui/floating_point_rad.rs

## Purpose
This UI test exercises `clippy::suboptimal_flops` coverage for floating point rad scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::suboptimal_flops
- Functions: const_context, issue9391, main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include issue9391, main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::suboptimal_flops)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::suboptimal_flops, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 36 lines, 1160 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::suboptimal_flops)].
- Inline comments mark expected behavior, including: Allow suboptimal_flops in constant context; Cases where the lint shouldn't be applied.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
