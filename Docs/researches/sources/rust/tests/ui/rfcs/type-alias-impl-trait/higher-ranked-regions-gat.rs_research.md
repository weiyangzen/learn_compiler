# Research: sources/rust/tests/ui/rfcs/type-alias-impl-trait/higher-ranked-regions-gat.rs

## Purpose
- This Rust UI test focuses on higher-ranked region diagnostics for impl Trait and TAIT. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `higher-ranked-regions-gat.rs`.
- Source comments describe intent: Regression test for #97098..

## Important APIs/Data Structures
- Declared items include 1 trait, 4 types, 1 struct, 2 fns: `trait Trait`, `type Assoc`, `type Foo`, `type FooAssoc`, `struct Struct`, `type Assoc`, `fn foo`, `fn main`.
- Notable crate/item attributes: `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Foo)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR: expected generic lifetime parameter, found `'a``.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Feature gates/unstable switches: `type_alias_impl_trait`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 1 total (1 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 23; non-empty lines: 17.
- Item count by scan: 8; inline diagnostic count: 1; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
