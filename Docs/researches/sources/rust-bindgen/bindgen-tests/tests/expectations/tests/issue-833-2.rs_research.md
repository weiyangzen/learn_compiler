# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-833-2.rs

## Purpose
checks a second nsTArray emission variant.

## Important APIs/Data Structures
struct `nsTArray` with this variant's field shape.

## Control Flow
no runtime behavior.

## Dependencies
standalone generated struct.

## Integration Points
integrates another reduced template/container shape into expectation coverage.

## Risks
risk is conflating generic and non-generic variants.

## Test/Build Signals
successful compilation is the test signal.
