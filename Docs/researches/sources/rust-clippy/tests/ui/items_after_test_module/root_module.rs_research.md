# Research: sources/rust-clippy/tests/ui/items_after_test_module/root_module.rs

## Purpose
This UI test exercises `clippy::items_after_test_module`, `clippy::allow_attributes` coverage for root module scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::items_after_test_module, clippy::allow_attributes
- Functions: main, should_not_lint, hi, should_lint
- Macros: should_lint
- API families used: numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, should_not_lint, should_lint, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.

## Dependencies
- Crate attributes: #![warn(clippy::items_after_test_module)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::items_after_test_module, clippy::allow_attributes, allowing the harness to run the focused scenario without external setup.
- Module declarations such as tests define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 22 lines, 406 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::items_after_test_module)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
