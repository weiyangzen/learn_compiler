# Research: sources/rust/library/std/tests/minmax-stability-issue-23687.rs

## Purpose
This regression test verifies the stability behavior of `min` and `max`: when values compare equal, the returned value should preserve the documented left/right choice for both generic and iterator-style comparisons.

## Important APIs/Data Structures
The file defines values whose ordering key can compare equal while carrying distinguishable identity. It exercises `std::cmp::min`, `std::cmp::max`, and iterator min/max-related behavior through comparisons on custom data.

## Control Flow
The tests construct equal-ordering candidates and assert that `min` and `max` return the expected candidate rather than an arbitrary equal value. This catches changes in comparison branching such as using `<` versus `<=`.

## Dependencies
It depends on standard comparison traits and std min/max functions. There are no external helper modules.

## Integration Points
This test connects trait-based ordering to public stability guarantees in `std::cmp` and iterator extrema selection.

## Risks
Equal-key cases are easy to regress when optimizing comparisons. A change that preserves numeric result but swaps identity would break callers relying on stable tie behavior.

## Test/Build Signals
Passing assertions indicate tie behavior remains stable for the covered cases. Compile success also confirms the comparison trait implementations match the tested APIs.
