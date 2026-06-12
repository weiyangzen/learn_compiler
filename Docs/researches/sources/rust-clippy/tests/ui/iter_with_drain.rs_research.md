# Research: sources/rust-clippy/tests/ui/iter_with_drain.rs

## Purpose
This UI test exercises `clippy::needless_collect`, `clippy::drain_collect`, `clippy::iter_with_drain` coverage for iter with drain scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::needless_collect, clippy::drain_collect, clippy::iter_with_drain
- Functions: full, closed, should_not_help, _closed_range, _with_mut, should_not_help_0, main
- Structs: Bomb
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include should_not_help, should_not_help_0, main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(unused_mut)]; #![allow(clippy::needless_collect, clippy::drain_collect)]; #![warn(clippy::iter_with_drain)]
- Imports: std::collections::{BinaryHeap, HashMap, HashSet, VecDeque}

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::needless_collect, clippy::drain_collect, clippy::iter_with_drain, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 65 lines, 2245 bytes.
- Lint levels are declared with crate attributes, including #![allow(unused_mut)]; #![allow(clippy::needless_collect, clippy::drain_collect)]; #![warn(clippy::iter_with_drain)].
- Inline comments mark expected behavior, including: will emits unused mut warnings after fixing; will emits needless collect warnings after fixing.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
