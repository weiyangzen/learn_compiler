# Research: sources/rust/tests/ui/rfcs/rfc-2126-extern-absolute-paths/auxiliary/xcrate.rs

## Purpose
- This Rust UI test focuses on absolute paths for extern crates. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `xcrate.rs`.

## Important APIs/Data Structures
- Declared items include 2 structs: `struct S`, `struct Z`.
- Notable crate/item attributes: `#[derive(Debug)]`.

## Control Flow
- Control flow is mostly declarative: item definitions, constants, attributes, or patterns are enough for the compiler pass under test to run.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.
- Because it lives under an `auxiliary` directory, this crate is intended to be built by neighboring UI tests through `aux-build` directives rather than being the primary diagnostic test.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 5; non-empty lines: 4.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
