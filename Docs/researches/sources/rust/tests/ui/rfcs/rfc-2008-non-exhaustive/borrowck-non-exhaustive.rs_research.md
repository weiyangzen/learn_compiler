# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/borrowck-non-exhaustive.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `borrowck-non-exhaustive.rs`.
- Source comments describe intent: Test that the borrow checker considers `#[non_exhaustive]` when checking / whether a match contains a discriminant read..

## Important APIs/Data Structures
- Declared items include 1 enum, 1 fn: `enum LocalNonExhaustive`, `fn main`.
- Notable crate/item attributes: `#[non_exhaustive]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR cannot use `x` because it was mutably borrowed`, `ERROR cannot use `x` because it was mutably borrowed`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Compile-test auxiliary crates: `monovariants.rs`.
- External crates imported in the test crate: `monovariants`.
- Rust paths pulled into scope: `monovariants::NonExhaustiveMonovariant`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `aux-build:monovariants.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `aux-build:monovariants.rs`.
- Inline diagnostic annotations: 2 total (2 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 30; non-empty lines: 26.
- Item count by scan: 2; inline diagnostic count: 2; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
