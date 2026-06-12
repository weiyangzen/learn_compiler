# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/guard-lifetime-2.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `guard-lifetime-2.rs`.
- Source comments describe intent: References to by-mutable-ref bindings in an if-let guard *can* be used after the guard..

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.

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
- Line count: 14; non-empty lines: 12.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
