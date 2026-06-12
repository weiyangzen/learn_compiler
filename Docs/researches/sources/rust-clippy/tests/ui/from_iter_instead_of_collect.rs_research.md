# Research: sources/rust-clippy/tests/ui/from_iter_instead_of_collect.rs

## Purpose
This UI test exercises `clippy::from_iter_instead_of_collect`, `clippy::useless_vec`, `clippy::manual_repeat_n` coverage for from iter instead of collect scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::from_iter_instead_of_collect, clippy::useless_vec, clippy::manual_repeat_n
- Functions: from_iter, main, issue14581, test_implicit_generic_args
- Structs: Foo, S
- Impl blocks: FromIterator<bool> for Foo, FromIterator<&'a bool> for Foo, FromIterator<&'l T> for S<'l, T, A, B>
- API families used: iterator adapters, collection APIs, conversion traits/APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include from_iter, main, issue14581, test_implicit_generic_args, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::from_iter_instead_of_collect)]; #![allow(unused_imports)]; #![allow(clippy::useless_vec, clippy::manual_repeat_n)]
- Imports: std::collections::{BTreeMap, BTreeSet, HashMap, VecDeque}; std::collections

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::from_iter_instead_of_collect, clippy::useless_vec, clippy::manual_repeat_n, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 118 lines, 3507 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::from_iter_instead_of_collect)]; #![allow(unused_imports)]; #![allow(clippy::useless_vec, clippy::manual_repeat_n)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
