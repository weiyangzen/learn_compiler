# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/loop-mutability.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `loop-mutability.rs`.

## Important APIs/Data Structures
- Declared items include 3 fns: `fn split_last`, `fn assign_twice`, `fn main`.
- Notable crate/item attributes: `#[allow(irrefutable_let_patterns)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 17; non-empty lines: 14.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
