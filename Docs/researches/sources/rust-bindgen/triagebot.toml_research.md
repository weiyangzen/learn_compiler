# Research: sources/rust-bindgen/triagebot.toml

## Purpose
This configures Rust triagebot behavior for rust-bindgen issue labeling and assignment.

## Important APIs/data structures
The `[relabel]` section permits unauthenticated relabeling for selected label patterns and names. `[autolabel."A-C++"]` applies the C++ area label when changed files match `**/*.cpp`, `**/*.cc`, or `**/*.hpp`. `[assign]` is present as an empty section.

## Control flow
There is no code control flow. triagebot reads the file in response to repository events and applies label/assignment policies.

## Dependencies
It depends on triagebot's TOML schema and GitHub label names matching the configured values.

## Integration points
GitHub issue and PR workflows use this configuration for contributor commands and automatic C++ labeling.

## Risks
Label renames can make allowed labels stale. Broad unauthenticated relabel permissions should stay limited to expected label prefixes and known labels.

## Test/build signals
Signals are triagebot accepting relabel commands and applying `A-C++` when matching files are changed.
