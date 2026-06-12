# Research: sources/rust/src/tools/clippy/tests/workspace_test/build.rs

## Purpose
Build script intentionally denied `clippy::print_stdout` while printing from build-script context, testing whether Clippy applies that lint to build scripts in the workspace fixture. The source currently has 7 lines and 112 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
The only API is `fn main()` with a `println!` side effect.

## Control Flow
Cargo runs the build script before building the fixture crate; Clippy observes whether the denied lint is emitted for that context.

## Dependencies
Only standard build-script behavior and `println!` output.

## Integration Points
Part of the `workspace_test` Clippy integration fixture.

## Risks
Cargo build-script output semantics differ from ordinary binaries, so lint application changes can affect expected behavior.

## Test/Build Signals
Exercised when the fixture crate is checked by `cargo clippy` from `workspace.rs`.
