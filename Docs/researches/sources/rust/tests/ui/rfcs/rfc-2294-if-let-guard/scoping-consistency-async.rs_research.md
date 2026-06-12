# Research: sources/rust/tests/ui/rfcs/rfc-2294-if-let-guard/scoping-consistency-async.rs

## Purpose
- This Rust UI test focuses on if-let guards in match arms. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `scoping-consistency-async.rs`.
- Source comments describe intent: Check that temporaries in if-let guards are correctly scoped. / Regression test for #116079..

## Important APIs/Data Structures
- Declared items include 1 static, 3 fns: `static A`, `fn fun`, `fn funner`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; let-pattern control flow; async function lowering; unsafe function or ABI boundaries.

## Dependencies
- Harness compile flags: `-Zvalidate-mir`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `revisions: edition2021 edition2024 edition2018`; `[edition2021] edition:2021`; `[edition2024] edition:2024`; `[edition2018] edition:2018`; `compile-flags: -Zvalidate-mir`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `check-pass`; `revisions: edition2021 edition2024 edition2018`; `[edition2021] edition:2021`; `[edition2024] edition:2024`; `[edition2018] edition:2018`; `compile-flags: -Zvalidate-mir`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 33; non-empty lines: 28.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 6.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
