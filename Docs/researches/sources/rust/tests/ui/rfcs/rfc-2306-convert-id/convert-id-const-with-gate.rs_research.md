# Research: sources/rust/tests/ui/rfcs/rfc-2306-convert-id/convert-id-const-with-gate.rs

## Purpose
- This Rust UI test focuses on convert_id feature gating. It is expected to type-check successfully, and expected to build successfully, using a compact crate to pin compiler behavior for `convert-id-const-with-gate.rs`.
- Source comments describe intent: This test should pass since 'identity' is const fn..

## Important APIs/Data Structures
- Declared items include 1 fn, 1 const: `fn main`, `const _FOO`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `build-pass (FIXME(62277): could be check-pass?)`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `build-pass (FIXME(62277): could be check-pass?)`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 7; non-empty lines: 5.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
