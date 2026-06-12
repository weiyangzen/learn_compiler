# Research: sources/rust/src/tools/rustfmt/src/cargo-fmt/test/message_format.rs

## Purpose
This test module verifies how `cargo fmt --message-format` is translated into rustfmt command-line arguments.

## Important APIs/Data Structures
Tests call `convert_message_format_to_rustfmt_args` with mutable `Vec<String>` argument lists and compare exact results or error strings.

## Control Flow
Invalid formats return an allowed-values error. JSON format rejects existing `--check` or `--emit` args and otherwise appends `--emit json`. Human format leaves args unchanged. Short format appends `-l` unless either short or long files-with-diff flag is already present.

## Dependencies
It depends on the parent cargo-fmt module through `use super::*` and does not touch the filesystem or run subprocesses.

## Integration Points
These tests cover argument translation used before `run_rustfmt`, which affects cargo's short/json/human output modes.

## Risks
The assertions depend on exact error strings and argument ordering. If rustfmt's output-mode contract changes, both conversion logic and tests need updating.

## Test/Build Signals
Passing cargo-fmt unit tests indicate the message-format adapter preserves expected rustfmt flags and rejects incompatible combinations.
