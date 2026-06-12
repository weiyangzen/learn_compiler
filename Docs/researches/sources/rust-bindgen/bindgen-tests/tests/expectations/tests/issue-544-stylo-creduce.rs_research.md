# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-544-stylo-creduce.rs

## Purpose
captures a minimal Stylo codegen reduction.

## Important APIs/Data Structures
single `repr(C)` struct `a` with a generated placeholder field.

## Control Flow
no runtime control flow.

## Dependencies
standalone primitive/placeholder declaration.

## Integration Points
serves as a small regression fixture for bindgen's Stylo-oriented reductions.

## Risks
risk is item omission or placeholder layout drift.

## Test/Build Signals
successful compilation of the `repr(C)` struct is the build signal.
