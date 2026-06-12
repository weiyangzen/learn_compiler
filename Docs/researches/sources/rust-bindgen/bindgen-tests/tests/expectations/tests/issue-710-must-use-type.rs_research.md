# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-710-must-use-type.rs

## Purpose
checks generated `must_use` or annotation-sensitive type emission.

## Important APIs/Data Structures
structs `A`, `B`, and `C` with `repr(C)` layout.

## Control Flow
declaration-only snapshot.

## Dependencies
standalone primitive fields and attributes.

## Integration Points
integrates source annotations with Rust type generation without breaking layout.

## Risks
risk is missing attributes or incorrect struct field emission.

## Test/Build Signals
compilation and layout assertions for the three structs are the signals.
