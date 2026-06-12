# Research: sources/rust-clippy/tests/ui/get_first.rs

## Purpose
This UI test exercises `clippy::get_first`, `clippy::useless_vec` coverage for get first scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::get_first, clippy::useless_vec
- Functions: get, main
- Structs: Bar
- Impl blocks: Bar
- API families used: iterator adapters, collection APIs, conversion traits/APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::get_first)]; #![allow(clippy::useless_vec)]
- Imports: std::collections::{BTreeMap, HashMap, VecDeque}

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::get_first, clippy::useless_vec, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 54 lines, 1248 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::get_first)]; #![allow(clippy::useless_vec)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
