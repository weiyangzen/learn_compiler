# Research: sources/rust/tests/ui/diagnostic-width/flag-human.rs

## Purpose
Exercises diagnostic rendering at constrained widths, including wrapping, trimming, labels, tabs, and JSON or human output modes. In-file comments add: This test checks that `-Z output-width` effects the human error output by restricting it to an arbitrarily low value so that the effect is visible.

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution.

## Dependencies
Compiletest directives: revisions: ascii unicode; [ascii] compile-flags: --diagnostic-width=20; [unicode] compile-flags: -Zunstable-options --error-format=human-unicode --diagnostic-width=20.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Output can regress through changes in Unicode width accounting, tab expansion, trimming, or wrapping heuristics.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: revisions: ascii unicode; [ascii] compile-flags: --diagnostic-width=20; [unicode] compile-flags: -Zunstable-options --error-format=human-unicode --diagnostic-width=20.
