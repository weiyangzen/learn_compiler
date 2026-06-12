# Research: sources/rust/src/tools/collect-license-metadata/src/main.rs

## Purpose
Command-line entry point for generating or checking condensed license metadata for the Rust repository. The source currently has 71 lines and 2600 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Defines `diff_text` for human-readable diffs and `main() -> Result<(), Error>` for argument handling, REUSE collection, tree simplification, serialization, comparison, and writing.

## Control Flow
The tool obtains license data through `reuse`, interns licenses, builds and simplifies the path tree, serializes the result, then either compares it with an existing destination or writes updated output depending on invocation state.

## Dependencies
Depends on local `licenses`, `path_tree`, `reuse`, and `spdx` modules plus `anyhow`, `similar::TextDiff`, and `PathBuf`.

## Integration Points
Used by Rust repository maintenance/CI to keep generated license metadata synchronized with source files and REUSE annotations.

## Risks
External REUSE behavior and repository path layout drive correctness. Diff output must remain clear enough for CI failures. Writing mode should not mask parser or simplification errors.

## Test/Build Signals
`cargo run -p collect-license-metadata -- ...` in check/write modes and `cargo test -p collect-license-metadata` provide build and behavioral signals.
