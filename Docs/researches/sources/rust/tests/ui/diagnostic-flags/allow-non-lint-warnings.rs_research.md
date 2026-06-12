# Research: sources/rust/tests/ui/diagnostic-flags/allow-non-lint-warnings.rs

## Purpose
Exercises rustc diagnostic command-line flag behavior and emitted formatting. In-file comments add: ! Check that `-A warnings` cli flag applies to non-lint warnings as well. !

## Important APIs/Data Structures
Primary Rust items: `fn non_constant`, `const fn`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution.

## Dependencies
Compiletest directives: revisions: without_flag with_flag; check-pass; compile-flags: -Zunleash-the-miri-inside-of-you; [with_flag] compile-flags: -Awarnings.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
The main risk is that a compiler diagnostic or compiletest normalization change invalidates the expected output without changing the source.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: revisions: without_flag with_flag; check-pass; compile-flags: -Zunleash-the-miri-inside-of-you; [with_flag] compile-flags: -Awarnings.
