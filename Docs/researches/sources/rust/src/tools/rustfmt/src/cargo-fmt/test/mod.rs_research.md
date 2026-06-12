# Research: sources/rust/src/tools/rustfmt/src/cargo-fmt/test/mod.rs

## Purpose
This is the root unit test module for `cargo-fmt`, covering CLI parsing basics and including focused submodules for message-format and target discovery.

## Important APIs/Data Structures
It imports the parent module with `use super::*` and declares `mod message_format` and `mod targets`. Tests exercise `Opts::parse_from` and `Opts::command().try_get_matches_from`.

## Control Flow
The tests validate default option values, a representative valid command with packages, message format, check mode, and forwarded rustfmt options, unexpected positional/flag errors, mandatory `--` separator behavior for rustfmt args, grouped and repeated package arguments, and missing package argument failures.

## Dependencies
It depends on Clap's parser and command factory behavior as configured by `Opts`.

## Integration Points
These tests protect the public `cargo fmt` interface before execution reaches target discovery or rustfmt subprocess spawning.

## Risks
Because Clap behavior and diagnostics can change across versions, parser tests may need adjustment after dependency updates. The tests focus on parsing, not side effects.

## Test/Build Signals
Passing unit tests show `cargo fmt` accepts and rejects the expected CLI shapes and preserves forwarded rustfmt options after `--`.
