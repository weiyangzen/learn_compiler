# Research: sources/rust-clippy/tests/ui/floating_point_mul_add.rs

## Purpose
This UI test exercises `clippy::suboptimal_flops` coverage for floating point mul add scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::suboptimal_flops
- Functions: in_const_context, main, _issue11831, add, _issue14897, issue16573
- Structs: NotAFloat
- Impl blocks: std::ops::Add<f64> for NotAFloat
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, issue16573, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::suboptimal_flops)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::suboptimal_flops, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 127 lines, 2829 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::suboptimal_flops)].
- Inline comments mark expected behavior, including: Allow suboptimal_ops in constant context; Cases where the lint shouldn't be applied.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
