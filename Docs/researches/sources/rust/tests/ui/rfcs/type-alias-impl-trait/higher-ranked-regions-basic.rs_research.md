# Research: sources/rust/tests/ui/rfcs/type-alias-impl-trait/higher-ranked-regions-basic.rs

## Purpose
- This Rust UI test focuses on higher-ranked region diagnostics for impl Trait and TAIT. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `higher-ranked-regions-basic.rs`.
- Source comments describe intent: Basic tests for opaque type inference under for<_> binders. / Same as the above, but make sure that different placeholder regions are not equal. / non-defining use because 'static is used..

## Important APIs/Data Structures
- Declared items include 1 trait, 17 types, 9 fns: `trait Trait`, `type Ty`, `type Ty`, `type Opq`, `fn test`, `fn test`, `type Opq0`, `type Opq1`, `type Opq2`, `fn test`, `type Opq0`, `type Opq1`, ... plus 15 more.
- Notable crate/item attributes: `#![feature(type_alias_impl_trait)]`, `#[define_opaque(Opq)]`, `#[define_opaque(Opq2)]`, `#[define_opaque(Opq0)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR: expected generic lifetime parameter, found `'a``, `^ ERROR hidden type for `impl Sized` captures lifetime that does not appear in bounds`, `^ ERROR hidden type for `capture_tait::Opq0` captures lifetime that does not appear in bounds`, `| ERROR expected generic lifetime parameter, found `'a``, `| ERROR: expected generic lifetime parameter, found `'b``, `... plus 2 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Rust paths pulled into scope: `super::*`.
- Feature gates/unstable switches: `type_alias_impl_trait`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 7 total (7 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 89; non-empty lines: 78.
- Item count by scan: 27; inline diagnostic count: 7; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
