# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/temporary-early-drop.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `temporary-early-drop.rs`.
- Source comments describe intent: issue-103476.

## Important APIs/Data Structures
- Declared items include 2 structs, 3 fns, 1 trait: `struct Pd`, `fn it`, `struct It`, `trait Tr`, `fn f`, `fn main`.
- Notable crate/item attributes: `#![allow(irrefutable_let_patterns)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `revisions: edition2021 edition2024`; `[edition2021] edition: 2021`; `[edition2024] edition: 2024`; `check-pass`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `revisions: edition2021 edition2024`; `[edition2021] edition: 2021`; `[edition2024] edition: 2024`; `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 28; non-empty lines: 21.
- Item count by scan: 6; inline diagnostic count: 0; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
