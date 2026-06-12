# Research: sources/rust/src/tools/rustfmt/check_diff/tests/check_diff.rs

## Purpose
This test module validates local file discovery and diff detection behavior for the `check_diff` library without building real rustfmt binaries.

## Important APIs/Data Structures
It defines `DoNothingFormatter` and `AddWhiteSpaceFormatter` implementations of `CodeFormatter`. It exercises `Repository`, `RustFmtFileFinder`, `CheckDiffRunners`, and `check_diff`.

## Control Flow
The first two tests create temporary directories with `.rs` files and assert the finder counts one non-nested file or two nested files. The diff tests create a temp repo containing a Rust file, run `check_diff` with either identical formatters or a whitespace-adding feature formatter, and assert the error count is zero or nonzero.

## Dependencies
The tests depend on temporary directories, file creation, and the library's default `format_code_from_path` implementation reading file text before calling fake formatters.

## Integration Points
These tests cover the same producer/worker path used by the CLI, but replace subprocess formatting with deterministic in-process formatters.

## Risks
The fake formatters return empty output or simple whitespace, so they do not cover rustfmt subprocess errors, ignore-list behavior, or multi-repository concurrency under load.

## Test/Build Signals
Passing tests show that basic file enumeration and diff collection semantics are intact. They are part of `cd check_diff && cargo test`.
