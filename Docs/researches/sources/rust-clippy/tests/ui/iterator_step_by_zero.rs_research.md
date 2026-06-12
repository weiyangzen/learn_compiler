# Research: sources/rust-clippy/tests/ui/iterator_step_by_zero.rs

## Purpose
This UI test exercises `clippy::useless_vec`, `clippy::iterator_step_by_zero` coverage for iterator step by zero scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::useless_vec, clippy::iterator_step_by_zero
- Functions: main, step_by
- Structs: NotIterator
- Impl blocks: NotIterator
- API families used: iterator adapters, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(clippy::useless_vec)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::useless_vec, clippy::iterator_step_by_zero, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 39 lines, 844 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::useless_vec)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
