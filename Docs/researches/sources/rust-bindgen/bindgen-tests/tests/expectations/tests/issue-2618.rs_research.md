# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2618.rs

## Purpose
validates unsigned integer constant sizing around 32-bit and 64-bit signed-boundary values.

## Important APIs/Data Structures
constants `val1` through `val12` with `u32` and `u64` types.

## Control Flow
all behavior is compile-time constant evaluation.

## Dependencies
standalone primitive integer constants.

## Integration Points
integrates with bindgen's constant evaluator for large integer literals.

## Risks
risk is overflow, signedness regression, or choosing signed Rust types for boundary-crossing values.

## Test/Build Signals
build signal is Rust accepting each literal at the generated unsigned type.
