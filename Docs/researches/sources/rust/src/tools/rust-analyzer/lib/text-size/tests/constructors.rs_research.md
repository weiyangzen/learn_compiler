# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/tests/constructors.rs

## Purpose
This test verifies `TextSize::of` constructors for supported primitive text-like inputs and shows manual aggregation for unsupported composite inputs.

## Important APIs/Data Structures
`BadRope<'a>` is a local wrapper over string slices with its own `text_len` method. The test uses `TextSize::of` for `char`, `&str`, and `&String`.

## Control Flow
The test constructs each supported input and calls `TextSize::of`. `BadRope::text_len` sums slice lengths by mapping each slice through `TextSize::of`.

## Dependencies
It depends on `text_size::TextSize`.

## Integration Points
This test reflects the sealed `TextLen` design: downstream types cannot implement `TextLen` directly but can compute their length externally.

## Risks
If new `TextLen` implementations are added, tests should document them. If `TextSize::of` becomes less restrictive, this test may no longer capture the intended sealing boundary.

## Test/Build Signals
Run with `cargo test -p text-size`. Failures indicate constructor or trait-bound regressions.
