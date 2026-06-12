# Research: sources/rust/src/tools/rust-analyzer/.github/rust.json

## Purpose
This file defines a GitHub Actions problem matcher for Rust compiler diagnostics.

## Important APIs/Data Structures
The JSON config contains matcher patterns for Rust output so GitHub can annotate files and lines from compiler/test logs.

## Control Flow
CI steps register it with `echo "::add-matcher::.github/rust.json"`, after which GitHub parses subsequent logs according to this matcher.

## Dependencies
It depends on GitHub Actions problem matcher schema and rustc diagnostic text formats.

## Integration Points
The CI workflow registers this matcher in Rust-related jobs to improve annotation quality.

## Risks
Rust diagnostic format changes can reduce matching accuracy. Over-broad patterns can create wrong annotations.

## Test/Build Signals
The signal is visible GitHub annotations on Rust errors in CI logs.
