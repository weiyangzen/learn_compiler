# Research: sources/rust/tests/ui/diagnostic-flags/error-format-short.rs

## Purpose
Exercises rustc diagnostic command-line flag behavior and emitted formatting. In-file comments add: ! Check that compile errors are formatted in the "short" style ! when `--error-format=short` is used.

## Important APIs/Data Structures
Primary Rust items: `fn foo`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution.

## Dependencies
Compiletest directives: compile-flags: --error-format=short.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
The main risk is that a compiler diagnostic or compiletest normalization change invalidates the expected output without changing the source.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: compile-flags: --error-format=short.
