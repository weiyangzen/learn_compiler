# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/auxiliary/unstable.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `unstable.rs`.

## Important APIs/Data Structures
- Declared items include 2 enums, 2 fns, 2 structs: `enum UnstableEnum`, `enum OnlyUnstableEnum`, `fn new`, `struct UnstableStruct`, `struct OnlyUnstableStruct`, `fn new`.
- Notable crate/item attributes: `#![feature(staged_api)]`, `#![stable(feature = "stable_test_feature", since = "1.0.0")]`, `#[stable(feature = "stable_test_feature", since = "1.0.0")]`, `#[non_exhaustive]`, `#[unstable(feature = "unstable_test_feature", issue = "none")]`, `#[derive(Default)]`.

## Control Flow
- The file is organized around helper functions `new`, `new`, which compiletest exercises by type checking the whole crate.

## Dependencies
- Feature gates/unstable switches: `staged_api`.
- Because it lives under an `auxiliary` directory, this crate is intended to be built by neighboring UI tests through `aux-build` directives rather than being the primary diagnostic test.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- Auxiliary crate coupling means crate names, visibility, and metadata flags must remain consistent across files.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 60; non-empty lines: 54.
- Item count by scan: 6; inline diagnostic count: 0; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
