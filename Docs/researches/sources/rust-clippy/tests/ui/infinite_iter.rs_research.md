# Research: sources/rust-clippy/tests/ui/infinite_iter.rs

## Purpose
This UI test exercises `clippy::double_ended_iterator_last`, `clippy::maybe_infinite_iter`, `clippy::infinite_iter` coverage for infinite iter scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::double_ended_iterator_last, clippy::maybe_infinite_iter, clippy::infinite_iter
- Functions: square_is_lower_64, infinite_iters, potential_infinite_iters, main, from_iter, check_collect
- Structs: C
- Impl blocks: FromIterator<i32> for C
- API families used: format!/println!/write! family, iterator adapters, collection APIs, conversion traits/APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, from_iter, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(clippy::double_ended_iterator_last)]
- Imports: std::iter::repeat; std::collections::HashSet

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::double_ended_iterator_last, clippy::maybe_infinite_iter, clippy::infinite_iter, allowing the harness to run the focused scenario without external setup.
- Module declarations such as finite_collect define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 110 lines, 2633 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::double_ended_iterator_last)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
