# Research: sources/rust/src/tools/run-make-support/src/diff/tests.rs

## Purpose
This file validates the `Diff` builder's successful comparison, failure output, and normalization behavior.

## Important APIs/Data Structures
It uses the public `diff()` constructor and chained `expected_text`, `actual_text`, `normalize`, and `run` methods.

## Control Flow
`test_diff` compares identical text. `test_should_panic` captures a panic from reordered lines and asserts the exact unified diff message. `test_normalize` replaces elapsed time in actual output before comparing against a placeholder expected string.

## Dependencies
It depends on the sibling `diff` module and Rust panic catching.

## Integration Points
These tests guard the diagnostic format consumed by run-make snapshot tests.

## Risks
The exact panic string assertion is useful but brittle if `similar` changes diff formatting.

## Test/Build Signals
Passing tests indicate core diff success/failure paths and regex normalization work.
