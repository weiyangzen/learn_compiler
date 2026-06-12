# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/ssr.rs

## Purpose
This file implements structured search and structured search-replace CLI commands.

## Important APIs/Data Structures
`flags::Ssr::run` applies `SsrRule` values through `ide_ssr::MatchFinder`. `flags::Search::run` applies `SsrPattern` values and optionally prints debug information for syntax nodes matching an exact snippet.

## Control Flow
Both commands load the current directory as a Cargo workspace with all targets and test cfg. `ssr` builds a matcher, adds rules, computes edits, reads each affected file from the database, applies edits, and writes results to disk. `search` builds a matcher, adds search patterns, and either prints debug info for exact snippets across local roots or prints flattened matched text.

## Dependencies
It depends on `ide_ssr`, `load_cargo`, `project_model`, `ide_db`, and standard filesystem writes.

## Integration Points
These commands expose rust-analyzer's SSR engine for command-line use. `ssr` is one of the listed CLI modules that mutates user source files directly.

## Risks
`ssr` writes transformed contents to disk without prompting or formatting. Workspace loading always runs build scripts and proc macros through sysroot settings. Debug search is intended for development and may not be useful as stable machine output.

## Test/Build Signals
There are no local tests in this file. Observable signals are edited files for `ssr`, printed match/debug output for `search`, and any workspace-loading errors.
