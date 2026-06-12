# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli.rs

## Purpose
This module is the root for rust-analyzer batch CLI commands and shared CLI utilities. It declares submodules, exposes verbosity handling, and provides helpers used across command implementations.

## Important APIs/Data Structures
`Verbosity` has `Spammy`, `Verbose`, `Normal`, and `Quiet` variants with helper predicates. `read_stdin` reads all stdin into a `String`. `report_metric` emits `METRIC:<name>:<value>:<unit>` only when `RA_METRICS` is set. `print_memory_usage` reports per-query memory, VFS memory, unaccounted memory, and remaining allocation. `full_name_of_item` builds module-qualified item names.

## Control Flow
The module itself has little runtime control flow; subcommands are dispatched from `main.rs`. Shared helpers are called from command modules for stdin handling, metrics, memory reporting, and name formatting.

## Dependencies
It imports HIR and IDE database types, `itertools::Itertools`, `AnalysisHost`, `Vfs`, and standard input APIs. Submodules depend on broader rust-analyzer crates.

## Integration Points
This file connects `flags.rs` command structs to implementation modules and gives all CLI commands a common verbosity and reporting vocabulary.

## Risks
`print_memory_usage` consumes `AnalysisHost` and `Vfs` by dropping them to calculate memory deltas, so it must only be called at the end of workflows. Metrics are stdout text lines, so consumers depend on that exact prefix format.

## Test/Build Signals
The module is covered indirectly by every CLI command build. `RA_METRICS` output and verbose memory output are observable runtime signals.
