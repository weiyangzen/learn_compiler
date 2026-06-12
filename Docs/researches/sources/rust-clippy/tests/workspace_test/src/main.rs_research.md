# Research: sources/rust-clippy/tests/workspace_test/src/main.rs

## Purpose
Root binary fixture for `workspace_test`.

## Important APIs/Data Structures
Contains only `#![deny(rust_2018_idioms)]` and empty `main`.

## Control Flow
No runtime logic; it compiles as the workspace root crate.

## Dependencies
Depends on Rust 2018 idiom lint availability.

## Integration Points
Provides a minimal root package around the workspace fixture.

## Risks
Adding code here can introduce unrelated lint failures.

## Test/Build Signals
Successful `cargo clippy` of the workspace root should compile this file cleanly.
