# Research: sources/rust-clippy/tests/ui/floating_point_powf.rs

## Purpose
This UI test exercises `clippy::suboptimal_flops`, `clippy::imprecise_flops`, `clippy::unnecessary_cast` coverage for floating point powf scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::suboptimal_flops, clippy::imprecise_flops, clippy::unnecessary_cast
- Functions: main
- Macros: m
- API families used: numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::suboptimal_flops, clippy::imprecise_flops)]; #![allow(clippy::unnecessary_cast)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::suboptimal_flops, clippy::imprecise_flops, clippy::unnecessary_cast, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 92 lines, 2575 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::suboptimal_flops, clippy::imprecise_flops)]; #![allow(clippy::unnecessary_cast)].
- Inline comments mark expected behavior, including: FIXME(f16_f128): add tests for these types when `powf` is available; Cases where the lint shouldn't be applied.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
