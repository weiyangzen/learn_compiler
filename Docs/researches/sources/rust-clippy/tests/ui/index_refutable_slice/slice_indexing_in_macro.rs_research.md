# Research: sources/rust-clippy/tests/ui/index_refutable_slice/slice_indexing_in_macro.rs

## Purpose
This UI test exercises `clippy::index_refutable_slice` coverage for slice indexing in macro scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::index_refutable_slice
- Functions: main
- Macros: if_let_slice_macro
- API families used: format!/println!/write! family, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.

## Dependencies
- Crate attributes: #![deny(clippy::index_refutable_slice)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::index_refutable_slice, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.
- Bounds reasoning is central; false positives can turn safe idioms or macro-generated code into noisy diagnostics.

## Test/Build Signals
- Source size: 23 lines, 559 bytes.
- Lint levels are declared with crate attributes, including #![deny(clippy::index_refutable_slice)].
- Inline comments mark expected behavior, including: This would normally be linted; Don't lint this; Do lint this.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
