# Research: sources/rust/tests/ui/rfcs/rfc-3348-c-string-literals/edition-2015-2018-lexing.rs

## Purpose
- This Rust UI test focuses on C string literal lexing, typing, and diagnostics. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `edition-2015-2018-lexing.rs`.
- Source comments describe intent: Regression test for issue #113235. / Make sure that in pre-2021 editions we continue to parse the snippet / `c"hello"` as an identifier followed by a (normal) string literal and.

## Important APIs/Data Structures
- Declared items include 1 macro, 1 fn: `macro parse`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `revisions: edition2015 edition2018`; `[edition2015] edition: 2015`; `[edition2018] edition: 2018`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `check-pass`; `revisions: edition2015 edition2018`; `[edition2015] edition: 2015`; `[edition2018] edition: 2018`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 24; non-empty lines: 20.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
