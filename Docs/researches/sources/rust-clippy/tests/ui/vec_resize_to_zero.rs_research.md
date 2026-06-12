# Research: sources/rust-clippy/tests/ui/vec_resize_to_zero.rs

## Purpose
Tests warning when `Vec::resize(0, value)` should be replaced with `clear()` for integer literal zero lengths.

## Important APIs/Data Structures
Primary lint: `clippy::vec_resize_to_zero`. Uses `Vec::resize` on numeric and string vectors.

## Control Flow
The first resize to integer literal `0` triggers; nonzero resizes and currently unsupported non-integer value cases act as controls.

## Dependencies
Depends only on standard `Vec` behavior and Clippy UI expectations.

## Integration Points
Checks method-call receiver analysis and literal matching.

## Risks
Overextension to non-literal or non-integer cases may produce unsupported suggestions.

## Test/Build Signals
UI output expects one `vec_resize_to_zero` diagnostic.
