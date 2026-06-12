# Research: sources/rust-clippy/tests/ui/into_iter_on_ref.rs

## Purpose
This UI test exercises `clippy::useless_vec`, `clippy::needless_borrow`, `clippy::into_iter_on_ref` coverage for into iter on ref scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::useless_vec, clippy::needless_borrow, clippy::into_iter_on_ref
- Functions: main
- Structs: X
- API families used: iterator adapters, collection APIs, path/io APIs

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(clippy::useless_vec, clippy::needless_borrow)]; #![warn(clippy::into_iter_on_ref)]
- Imports: std::collections::*

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::useless_vec, clippy::needless_borrow, clippy::into_iter_on_ref, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 69 lines, 2263 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::useless_vec, clippy::needless_borrow)]; #![warn(clippy::into_iter_on_ref)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
