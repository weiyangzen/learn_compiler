# Research: sources/rust-clippy/tests/ui/issue_2356.rs

## Purpose
This UI test exercises `clippy::while_let_on_iterator` coverage for issue 2356 scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::while_let_on_iterator
- Functions: foo1, foo2, main
- Structs: Foo
- Impl blocks: Foo
- API families used: format!/println!/write! family, iterator adapters

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![deny(clippy::while_let_on_iterator)]; #![allow(unused_mut)]
- Imports: std::iter::Iterator

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::while_let_on_iterator, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 26 lines, 533 bytes.
- Lint levels are declared with crate attributes, including #![deny(clippy::while_let_on_iterator)]; #![allow(unused_mut)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
