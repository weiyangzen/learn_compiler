# Research: sources/rust-clippy/tests/ui/iter_not_returning_iterator.rs

## Purpose
This UI test exercises `clippy::iter_not_returning_iterator` coverage for iter not returning iterator scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::iter_not_returning_iterator
- Functions: iter, iter_mut, next, main
- Structs: Data, Counter, Data2, Counter2, S, S2
- Traits: Iter
- Impl blocks: Data, Data2, Iterator for Counter, Iter for (), S, S2
- API families used: iterator adapters, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include iter_mut, main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::iter_not_returning_iterator)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_not_returning_iterator, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 79 lines, 1093 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::iter_not_returning_iterator)].
- Inline comments mark expected behavior, including: Issue #8225.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
