# Research: sources/rust-clippy/tests/ui/iter_cloned_collect.rs

## Purpose
This UI test exercises `clippy::useless_vec` coverage for iter cloned collect scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::useless_vec
- Functions: main, from_iter, foo
- Structs: Example
- Impl blocks: iter::FromIterator<Example> for Vec<u8>
- API families used: iterator adapters, collection APIs, conversion traits/APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, from_iter, foo, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(unused)]; #![allow(clippy::useless_vec)]
- Imports: std::collections::{HashSet, VecDeque}; std::iter

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::useless_vec, allowing the harness to run the focused scenario without external setup.
- Module declarations such as issue9119 define local integration boundaries for item ordering and name resolution.

## Risks
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 62 lines, 1611 bytes.
- Lint levels are declared with crate attributes, including #![allow(unused)]; #![allow(clippy::useless_vec)].
- Inline comments mark expected behavior, including: Issue #3704; Issue #6808; Issue #6703.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
