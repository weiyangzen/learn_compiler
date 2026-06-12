# Research: sources/rust/tests/ui/rfcs/rfc-3348-c-string-literals/edition-spans.rs

## Purpose
- This Rust UI test focuses on C string literal lexing, typing, and diagnostics. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `edition-spans.rs`.
- Source comments describe intent: even if this crate is edition 2021, proc macros compiled using older / editions should still be able to observe the pre-2021 token behavior / adapted from tests/ui/rust-2021/reserved-prefixes-via-macro.rs.

## Important APIs/Data Structures
- Declared items include 1 const, 1 fn: `const _`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `assert!`.

## Dependencies
- External crates imported in the test crate: `count`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition: 2021`; `check-pass`; `proc-macro: count.rs`; `ignore-backends: gcc`.

## Risks
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `edition: 2021`; `check-pass`; `proc-macro: count.rs`; `ignore-backends: gcc`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert!`.

## Source-Local Evidence
- Line count: 17; non-empty lines: 13.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
