# Research: sources/rust/tests/ui/rmeta/rmeta-priv-warn.rs

## Purpose
- This Rust UI test focuses on metadata-only artifact emission and rmeta crate interactions. It is expected to type-check successfully, and expected to build successfully, using a compact crate to pin compiler behavior for `rmeta-priv-warn.rs`.
- Source comments describe intent: Test that we don't get warnings for non-pub main when only emitting metadata. / (#38273).

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.
- Notable crate/item attributes: `#[deny(warnings)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- Harness compile flags: `--emit=metadata`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `compile-flags: --emit=metadata`; `no-prefer-dynamic`; `build-pass (FIXME(62277): could be check-pass?)`.

## Risks
- Main risk is silent loss of coverage if the minimal code stops exercising the intended compiler path while still compiling.

## Test/Build Signals
- Compiletest directives: `compile-flags: --emit=metadata`; `no-prefer-dynamic`; `build-pass (FIXME(62277): could be check-pass?)`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 11; non-empty lines: 8.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 3.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
