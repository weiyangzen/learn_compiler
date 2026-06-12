# Research: sources/rust/tests/ui/diagnostic-flags/deduplicate-diagnostics.rs

## Purpose
Exercises rustc diagnostic command-line flag behavior and emitted formatting. In-file comments add: ! Test that `-Z deduplicate-diagnostics` flag properly deduplicates diagnostic messages. [duplicate]~| ERROR cannot find derive macro `Unresolved` in this scope

## Important APIs/Data Structures
Primary Rust items: `struct S`, `fn main`. Important attributes: `#[derive(Unresolved)]`, `#[deny("literal")]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: revisions: duplicate deduplicate; [deduplicate] compile-flags: -Z deduplicate-diagnostics=yes.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2. Representative annotations: ERROR: cannot find derive macro `Unresolved` in this scope; ERROR: malformed lint attribute input. Build/test controls: revisions: duplicate deduplicate; [deduplicate] compile-flags: -Z deduplicate-diagnostics=yes.
