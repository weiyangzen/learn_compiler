# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/match_with_exhaustive_patterns_same_crate.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `match_with_exhaustive_patterns_same_crate.rs`.
- Source comments describe intent: This checks that `non_exhaustive` annotations do not affect exhaustiveness checking within the / defining crate..

## Important APIs/Data Structures
- Declared items include 2 enums, 3 structs, 5 fns: `enum UninhabitedEnum`, `struct UninhabitedStruct`, `struct UninhabitedTupleStruct`, `enum UninhabitedVariants`, `struct A`, `fn empty_match_on_empty_enum`, `fn empty_match_on_empty_struct`, `fn empty_match_on_empty_tuple_struct`, `fn empty_match_on_enum_with_empty_variants_struct`, `fn main`.
- Notable crate/item attributes: `#![deny(unreachable_patterns)]`, `#![feature(never_type)]`, `#[non_exhaustive]`, `#[non_exhaustive] Tuple(!),`, `#[non_exhaustive] Struct { x: ! }`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover match arms and pattern checking.

## Dependencies
- Feature gates/unstable switches: `never_type`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 43; non-empty lines: 33.
- Item count by scan: 10; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
