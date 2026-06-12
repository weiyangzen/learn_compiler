# Research: sources/rust-clippy/tests/ui/iter_nth_zero.rs

## Purpose
This UI test exercises `clippy::iter_nth_zero` coverage for iter nth zero scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::iter_nth_zero
- Functions: nth, main, next
- Structs: Foo, Issue9820
- Impl blocks: Foo, Iterator for Issue9820
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::iter_nth_zero)]
- Imports: std::collections::HashSet

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_nth_zero, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 47 lines, 933 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::iter_nth_zero)].
- Inline comments mark expected behavior, including: Don't lint in implementations of `next`, as calling `next` in `next` is incorrect.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
