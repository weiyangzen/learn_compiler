# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-848-replacement-system-include.rs

## Purpose
checks output when replacement system includes participate in parsing.

## Important APIs/Data Structures
generic struct `nsTArray<T>` and surrounding allow attributes.

## Control Flow
declaration-only type emission.

## Dependencies
depends on Rust generics and primitive placeholder fields.

## Integration Points
integrates system include replacement behavior with generated Mozilla container types.

## Risks
risk is include replacement changing template visibility or field layout.

## Test/Build Signals
successful compilation of the generated generic struct is the signal.
