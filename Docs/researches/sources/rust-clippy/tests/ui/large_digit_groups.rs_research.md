# Research: sources/rust-clippy/tests/ui/large_digit_groups.rs

## Purpose
This UI test exercises `clippy::large_digit_groups` coverage for large digit groups scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::large_digit_groups
- Functions: main
- Macros: mac
- API families used: numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.

## Dependencies
- Crate attributes: #![warn(clippy::large_digit_groups)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::large_digit_groups, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 35 lines, 721 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::large_digit_groups)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
