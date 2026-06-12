# Research: sources/rust-clippy/tests/ui/inconsistent_digit_grouping.rs

## Purpose
This UI test exercises `clippy::inconsistent_digit_grouping`, `clippy::unreadable_literal`, `clippy::excessive_precision` coverage for inconsistent digit grouping scenarios. The source relies on its code shape and path placement rather than explicit crate-level lint attributes.

## Important APIs/Data Structures
- Lint targets: clippy::inconsistent_digit_grouping, clippy::unreadable_literal, clippy::excessive_precision
- Functions: main
- Macros: mac1, mac2
- API families used: numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.

## Dependencies
- No explicit imports or crate attributes; depends only on Rust prelude/core language constructs in this file.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::inconsistent_digit_grouping, clippy::unreadable_literal, clippy::excessive_precision, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 56 lines, 1350 bytes.
- Inline comments mark expected behavior, including: Issue #6096; Allow separating exponent with '_'.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
