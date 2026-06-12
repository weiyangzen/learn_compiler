# Research: sources/rust-clippy/tests/ui/inline_fn_without_body.rs

## Purpose
This UI test exercises `clippy::inline_fn_without_body`, `clippy::inline_always` coverage for inline fn without body scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::inline_fn_without_body, clippy::inline_always
- Functions: default_inline, always_inline, never_inline, has_body, main
- Traits: Foo

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::inline_fn_without_body)]; #![allow(clippy::inline_always)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::inline_fn_without_body, clippy::inline_always, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 21 lines, 366 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::inline_fn_without_body)]; #![allow(clippy::inline_always)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
