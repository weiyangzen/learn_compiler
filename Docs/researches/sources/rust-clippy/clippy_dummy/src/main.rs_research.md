# Research: sources/rust-clippy/clippy_dummy/src/main.rs

## Purpose
This file is a fallback binary body for the dummy crate. It should never run because the build script fails first.

## Important APIs/data structures
It contains only `fn main()` with a panic message.

## Control flow
If compilation somehow reaches and runs the binary, `main` panics immediately.

## Dependencies
There are no external dependencies in this file.

## Integration points
It is the default binary target for `clippy_dummy`, guarded by the failing build script.

## Risks
If `build.rs` were removed or bypassed, this binary would compile but fail only at runtime, weakening the install-time message.

## Test/build signals
Correct behavior is that this file is not reached during a normal Cargo build of `clippy_dummy`.
