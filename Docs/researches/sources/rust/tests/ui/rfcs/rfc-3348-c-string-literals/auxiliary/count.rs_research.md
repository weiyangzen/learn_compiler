# Research: sources/rust/tests/ui/rfcs/rfc-3348-c-string-literals/auxiliary/count.rs

## Purpose
- This Rust UI test focuses on C string literal lexing, typing, and diagnostics. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `count.rs`.

## Important APIs/Data Structures
- Declared items include 1 fn: `fn number_of_tokens`.
- Notable crate/item attributes: `#[proc_macro]`.

## Control Flow
- The file is organized around helper functions `number_of_tokens`, which compiletest exercises by type checking the whole crate.

## Dependencies
- External crates imported in the test crate: `proc_macro`.
- Rust paths pulled into scope: `proc_macro::TokenStream`, `std::str::FromStr`.
- Because it lives under an `auxiliary` directory, this crate is intended to be built by neighboring UI tests through `aux-build` directives rather than being the primary diagnostic test.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition: 2018`.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `edition: 2018`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 11; non-empty lines: 8.
- Item count by scan: 1; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
