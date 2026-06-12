# Research: sources/rust/tests/ui/rmeta/auxiliary/rmeta-meta.rs

## Purpose
- This Rust UI test focuses on metadata-only artifact emission and rmeta crate interactions. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `rmeta-meta.rs`.

## Important APIs/Data Structures
- Declared items include 1 struct, 1 fn: `struct Foo`, `fn missing_optimized_mir`.
- Notable crate/item attributes: `#![crate_type="rlib"]`.

## Control Flow
- The file is organized around helper functions `missing_optimized_mir`, which compiletest exercises by type checking the whole crate.
- Key execution/checking paths cover runtime assertions/macros: `println!`.

## Dependencies
- Harness compile flags: `--emit=metadata`.
- Because it lives under an `auxiliary` directory, this crate is intended to be built by neighboring UI tests through `aux-build` directives rather than being the primary diagnostic test.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `no-prefer-dynamic`; `compile-flags: --emit=metadata`.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.

## Test/Build Signals
- Compiletest directives: `no-prefer-dynamic`; `compile-flags: --emit=metadata`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `println!`.

## Source-Local Evidence
- Line count: 12; non-empty lines: 9.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
