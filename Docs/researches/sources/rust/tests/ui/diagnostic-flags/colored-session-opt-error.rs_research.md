# Research: sources/rust/tests/ui/diagnostic-flags/colored-session-opt-error.rs

## Purpose
Exercises rustc diagnostic command-line flag behavior and emitted formatting. In-file comments add: FIXME(#61117): Respect debuginfo-level-tests, do not force debuginfo-level=0

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution.

## Dependencies
Compiletest directives: check-pass; ignore-windows; compile-flags: -Cremark=foo --error-format=human --color=always; compile-flags: -Cdebuginfo=0.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
The main risk is that a compiler diagnostic or compiletest normalization change invalidates the expected output without changing the source.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: check-pass; compile-flags: -Cremark=foo --error-format=human --color=always; compile-flags: -Cdebuginfo=0.
