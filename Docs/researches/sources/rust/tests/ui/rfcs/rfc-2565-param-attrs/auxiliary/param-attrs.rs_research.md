# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/auxiliary/param-attrs.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `param-attrs.rs`.

## Important APIs/Data Structures
- Declared items include 1 macro, 1 fn: `macro checker`, `fn hello`.
- Notable crate/item attributes: `#[proc_macro_attribute]`, `#[angery(true)] c: u32) {}`.

## Control Flow
- The file is organized around helper functions `hello`, which compiletest exercises by type checking the whole crate.
- Key execution/checking paths cover unsafe function or ABI boundaries; runtime assertions/macros: `assert_eq!`.

## Dependencies
- External crates imported in the test crate: `proc_macro`.
- Rust paths pulled into scope: `proc_macro::TokenStream`.
- Because it lives under an `auxiliary` directory, this crate is intended to be built by neighboring UI tests through `aux-build` directives rather than being the primary diagnostic test.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`.

## Source-Local Evidence
- Line count: 37; non-empty lines: 34.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
