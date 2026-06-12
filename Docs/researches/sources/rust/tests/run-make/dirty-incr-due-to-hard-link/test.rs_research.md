# Research: sources/rust/tests/run-make/dirty-incr-due-to-hard-link/test.rs

## Purpose
This Rust binary entry point belongs to the `dirty-incr-due-to-hard-link` run-make test and supplies Rust code used to exercise the dirty incr due to hard link behavior under the local rmake script. The file has 31 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#[inline(never)]`; `#[cfg(any(rpass1, rpass3))]`; `fn a() -> i32 {`

## Important APIs/Data Structures
- function `a`
- function `a`
- function `main`
- function `evil`
- function `evil`
- mod `evil`

## Control Flow
When compiled as a binary, execution starts at `main`. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
