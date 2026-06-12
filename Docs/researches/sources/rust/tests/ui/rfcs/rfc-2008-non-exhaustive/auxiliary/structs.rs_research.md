# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/auxiliary/structs.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `structs.rs`.

## Important APIs/Data Structures
- Declared items include 6 structs, 1 fn: `struct NormalStruct`, `struct UnitStruct`, `struct TupleStruct`, `struct FunctionalRecord`, `fn default`, `struct NestedStruct`, `struct MixedVisFields`.
- Notable crate/item attributes: `#[derive(Default)]`, `#[non_exhaustive]`, `#[derive(Debug)]`.

## Control Flow
- The file is organized around helper functions `default`, which compiletest exercises by type checking the whole crate.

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
- Line count: 41; non-empty lines: 35.
- Item count by scan: 7; inline diagnostic count: 0; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
