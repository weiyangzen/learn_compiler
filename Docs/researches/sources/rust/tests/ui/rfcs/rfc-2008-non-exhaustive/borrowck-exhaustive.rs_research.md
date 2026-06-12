# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/borrowck-exhaustive.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `borrowck-exhaustive.rs`.
- Source comments describe intent: Test that the borrow checker doesn't consider checking an exhaustive pattern / as an access..

## Important APIs/Data Structures
- Declared items include 1 enum, 1 fn: `enum Local`, `fn main`.
- Notable crate/item attributes: `#![allow(dropping_references)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

## Dependencies
- Compile-test auxiliary crates: `monovariants.rs`.
- External crates imported in the test crate: `monovariants`.
- Rust paths pulled into scope: `monovariants::ExhaustiveMonovariant`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `aux-build:monovariants.rs`.
- Auxiliary build outputs must be available before this test is compiled, tying it to the neighboring auxiliary crate names listed above.

## Risks
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `check-pass`; `aux-build:monovariants.rs`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 32; non-empty lines: 26.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
