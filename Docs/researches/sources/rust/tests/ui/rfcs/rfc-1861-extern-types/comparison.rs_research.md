# Research: sources/rust/tests/ui/rfcs/rfc-1861-extern-types/comparison.rs

## Purpose
- This Rust UI test focuses on extern type handling. It is expected to build successfully, using a compact crate to pin compiler behavior for `comparison.rs`.
- Source comments describe intent: Foreign type tests not covering all operations / pointer comparison / field address computation.

## Important APIs/Data Structures
- Declared items include 1 type, 1 struct, 1 fn: `type ForeignType`, `struct Example`, `fn main`.
- Notable crate/item attributes: `#![feature(extern_types)]`, `#![allow(ambiguous_wide_pointer_comparisons)]`, `#[repr(C)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries; runtime assertions/macros: `assert!`.

## Dependencies
- Feature gates/unstable switches: `extern_types`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `only-nightly`; `build-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `only-nightly`; `build-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert!`.

## Source-Local Evidence
- Line count: 35; non-empty lines: 27.
- Item count by scan: 3; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
