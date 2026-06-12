# Research: sources/rust/tests/ui/rmeta/rmeta_meta_main.rs

## Purpose
- This Rust UI test focuses on metadata-only artifact emission and rmeta crate interactions. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `rmeta_meta_main.rs`.
- Source comments describe intent: Check that building a metadata crate finds an error with a dependent, / metadata-only crate..

## Important APIs/Data Structures
- Declared items include 1 fn: `fn main`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `ERROR struct `Foo` has no field named `field2``.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `rmeta-meta.rs`.
- External crates imported in the test crate: `rmeta_meta`.
- Rust paths pulled into scope: `rmeta_meta::Foo`.
- Harness compile flags: `--emit=metadata`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `compile-flags: --emit=metadata`; `aux-build:rmeta-meta.rs`; `no-prefer-dynamic`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `compile-flags: --emit=metadata`; `aux-build:rmeta-meta.rs`; `no-prefer-dynamic`.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 14; non-empty lines: 10.
- Item count by scan: 1; inline diagnostic count: 1; directive count: 3.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
