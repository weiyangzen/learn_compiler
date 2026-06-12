# Research: sources/rust-bindgen/bindgen-tests/src/lib.rs

## Purpose
Empty library root for the `bindgen-tests` crate. The crate's useful behavior is supplied by tests and build-script generated files rather than public library items.

## Important APIs/Data Structures
No public APIs or data structures are declared in this source file.

## Control Flow
Cargo still compiles this library target as an empty crate root while tests and generated modules provide the behavioral surface.

## Dependencies
Depends only on Cargo's default library target handling.

## Integration Points
Keeps the test crate structurally valid even when most logic lives under test directories.

## Risks
Adding code here would change the crate from a pure test harness into a library surface; leaving it empty means build success mostly proves crate structure, not behavior.

## Test/Build Signals
`cargo test -p bindgen-tests` should compile this empty root alongside test targets.
