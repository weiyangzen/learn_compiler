# Research: sources/rust-clippy/tests/ui/iter_overeager_cloned.rs

## Purpose
This UI test exercises `clippy::iter_overeager_cloned`, `clippy::redundant_iter_cloned`, `clippy::filter_next`, `clippy::let_unit_value` coverage for iter overeager cloned scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::iter_overeager_cloned, clippy::redundant_iter_cloned, clippy::filter_next, clippy::let_unit_value, clippy::useless_vec, clippy::double_ended_iterator_last
- Functions: main, test_move, bar, cloned_flatten, do_async, async_move_map, async_move_for_each, move_closure, async_move_not_capturing_param, move_closure_not_capturing_param
- Structs: S, Foo
- Impl blocks: Foo
- API families used: iterator adapters, collection APIs, conversion traits/APIs, numeric casts/arithmetic, synchronization/futures

## Control Flow
- Entry/driver functions include main, test_move, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![warn(clippy::iter_overeager_cloned, clippy::redundant_iter_cloned, clippy::filter_next)]; #![allow(

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_overeager_cloned, clippy::redundant_iter_cloned, clippy::filter_next, clippy::let_unit_value, clippy::useless_vec, clippy::double_ended_iterator_last, allowing the harness to run the focused scenario without external setup.
- Module declarations such as issue_16428 define local integration boundaries for item ordering and name resolution.

## Risks
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 166 lines, 4875 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::iter_overeager_cloned, clippy::redundant_iter_cloned, clippy::filter_next)]; #![allow(.
- Inline comments mark expected behavior, including: Should probably stay as it is.; Should NOT lint: async move block captures `item` by value; Should NOT lint: move closure captures `x` by value; Should lint: async move captures `y`, not `x`; Should lint: move closure captures `y`, not `x`.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
