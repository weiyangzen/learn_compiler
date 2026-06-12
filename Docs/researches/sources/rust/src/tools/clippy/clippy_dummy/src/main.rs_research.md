# Research: sources/rust/src/tools/clippy/clippy_dummy/src/main.rs

## Purpose
This binary source is a backstop for the dummy Clippy crate. It should never be reached in a successful build.

## Important APIs/Data Structures
The file defines only `fn main()`, which immediately panics with "This shouldn't even compile".

## Control Flow
If Cargo somehow proceeds past the build script, executing the binary panics immediately. The normal intended control flow is that `build.rs` exits with status 1 first.

## Dependencies
There are no external dependencies in this source file.

## Integration Points
It complements `clippy_dummy/build.rs` by making the crate unusable even if the build-script failure contract is bypassed.

## Risks
If packaging or build configuration disables build scripts, this file still compiles, and the failure shifts from build time to runtime. The panic text is intentionally terse because the real user-facing message belongs to the build script.

## Test/Build Signals
The expected package build signal is build-script failure, not this binary running. If tested directly, running the binary should panic immediately.
