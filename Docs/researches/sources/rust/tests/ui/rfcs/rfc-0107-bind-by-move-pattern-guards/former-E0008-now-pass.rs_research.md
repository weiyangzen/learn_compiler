# Research: sources/rust/tests/ui/rfcs/rfc-0107-bind-by-move-pattern-guards/former-E0008-now-pass.rs

## Purpose
- This Rust UI test focuses on move bindings across match patterns and guards. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `former-E0008-now-pass.rs`.
- Source comments describe intent: This test used to emit E0008 but now passed since `bind_by_move_pattern_guards` / have been stabilized..

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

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
- Line count: 11; non-empty lines: 9.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
