# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/variants_fictive_visibility.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is expected to type-check successfully, and expected to build successfully, using a compact crate to pin compiler behavior for `variants_fictive_visibility.rs`.
- Source comments describe intent: OK, `Struct` in value namespace is crate-private, so it's filtered away / and there's no conflict with the previously defined `const S`..

## Important APIs/Data Structures
- Declared items include 1 const, 1 fn: `const S`, `fn main`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- Compile-test auxiliary crates: `variants.rs`.
- External crates imported in the test crate: `variants`.
- Rust paths pulled into scope: `variants::NonExhaustiveVariants::Struct as S`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `build-pass (FIXME(62277): could be check-pass?)`; `aux-build:variants.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `build-pass (FIXME(62277): could be check-pass?)`; `aux-build:variants.rs`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 12; non-empty lines: 8.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
