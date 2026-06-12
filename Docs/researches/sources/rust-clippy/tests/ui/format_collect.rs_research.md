# Research: sources/rust-clippy/tests/ui/format_collect.rs

## Purpose
This UI test exercises `clippy::format_collect` coverage for format collect scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::format_collect
- Functions: hex_encode, hex_encode_deep, from_macro, with_block, main
- Macros: fmt
- API families used: format!/println!/write! family, iterator adapters, macros

## Control Flow
- Entry/driver functions include from_macro, with_block, main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(unused, dead_code)]; #![warn(clippy::format_collect)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::format_collect, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 35 lines, 699 bytes.
- Lint levels are declared with crate attributes, including #![allow(unused, dead_code)]; #![warn(clippy::format_collect)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
