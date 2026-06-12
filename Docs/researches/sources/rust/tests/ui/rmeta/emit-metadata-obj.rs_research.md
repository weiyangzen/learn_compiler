# Research: sources/rust/tests/ui/rmeta/emit-metadata-obj.rs

## Purpose
- This Rust UI test focuses on metadata-only artifact emission and rmeta crate interactions. It is expected to build successfully, using a compact crate to pin compiler behavior for `emit-metadata-obj.rs`.
- Source comments describe intent: A test for the emission of metadata + obj and other metadata + non-link / combinations. See issue #81117..

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- Harness compile flags: `--emit=metadata,obj`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `compile-flags:--emit=metadata,obj`; `build-pass`.

## Risks
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `compile-flags:--emit=metadata,obj`; `build-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 7; non-empty lines: 5.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
