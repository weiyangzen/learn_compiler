# Research: sources/rust/tests/ui/rfcs/rfc-2008-non-exhaustive/uninhabited/auxiliary/uninhabited.rs

## Purpose
- This Rust UI test focuses on non-exhaustive struct, enum, variant, and uninhabited-type semantics. It is serves as a compile-test regression case, using a compact crate to pin compiler behavior for `uninhabited.rs`.

## Important APIs/Data Structures
- Declared items include 3 enums, 7 structs: `enum UninhabitedEnum`, `struct UninhabitedStruct`, `struct PrivatelyUninhabitedStruct`, `struct UninhabitedTupleStruct`, `enum UninhabitedVariants`, `enum PartiallyInhabitedVariants`, `struct IndirectUninhabitedEnum`, `struct IndirectUninhabitedStruct`, `struct IndirectUninhabitedTupleStruct`, `struct IndirectUninhabitedVariants`.
- Notable crate/item attributes: `#![crate_type = "rlib"]`, `#![feature(never_type)]`, `#[non_exhaustive]`, `#[non_exhaustive] Tuple(!),`, `#[non_exhaustive] Struct { x: ! }`.

## Control Flow
- Control flow is mostly declarative: item definitions, constants, attributes, or patterns are enough for the compiler pass under test to run.

## Dependencies
- Feature gates/unstable switches: `never_type`.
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
- Line count: 38; non-empty lines: 28.
- Item count by scan: 10; inline diagnostic count: 0; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
