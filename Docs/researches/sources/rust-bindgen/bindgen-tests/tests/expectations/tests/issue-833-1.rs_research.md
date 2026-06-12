# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-833-1.rs

## Purpose
checks one nsTArray emission variant.

## Important APIs/Data Structures
struct `nsTArray`.

## Control Flow
declaration-only snapshot.

## Dependencies
standalone generated struct.

## Integration Points
integrates reduced Mozilla container naming into Rust.

## Risks
risk is name/arity mismatch against neighboring issue-833 variants.

## Test/Build Signals
successful compilation of the struct is the build signal.
