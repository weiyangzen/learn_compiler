# Research: sources/rust/tests/ui/rfcs/rfc-0000-never_patterns/macros.rs

## Purpose
- This Rust UI test focuses on never pattern parsing, type checking, reachability, and binding behavior. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `macros.rs`.
- Source comments describe intent: For backwards-compatibility, all the cases that parse as `Pattern` under the feature gate must / have been parse errors before. / For backwards compatibility this does not match `$p:pat`..

## Important APIs/Data Structures
- Declared items include 3 structs, 1 macro, 1 fn: `struct Pattern`, `struct Never`, `struct Other`, `macro detect_pat`, `fn main`.
- Notable crate/item attributes: `#![feature(never_patterns)]`, `#![allow(incomplete_features)]`, `#[derive(Debug, PartialEq, Eq)]`, `#[cfg(e2018)]`, `#[cfg(e2021)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking; runtime assertions/macros: `assert_eq!`.

## Dependencies
- Feature gates/unstable switches: `never_patterns`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `revisions: e2018 e2021`; `[e2018] edition:2018`; `[e2021] edition:2021`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`; `revisions: e2018 e2021`; `[e2018] edition:2018`; `[e2021] edition:2021`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 49; non-empty lines: 43.
- Item count by scan: 5; inline diagnostic count: 0; directive count: 4.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
