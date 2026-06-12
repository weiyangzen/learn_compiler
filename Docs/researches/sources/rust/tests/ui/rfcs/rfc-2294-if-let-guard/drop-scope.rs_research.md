# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/drop-scope.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `drop-scope.rs`.
- Source comments describe intent: Ensure that temporaries in if-let guards live for the arm / regression test for #118593.

## Important APIs/Data Structures
- Declared items include 3 fns: `fn get_temp`, `fn let_guard`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `revisions: edition2021 edition2024`; `[edition2021] edition:2021`; `[edition2024] edition:2024`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `check-pass`; `revisions: edition2021 edition2024`; `[edition2021] edition:2021`; `[edition2024] edition:2024`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 28; non-empty lines: 24.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
