# Research: sources/rust/tests/ui/type-alias-impl-trait/taint.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints, closure typing. It is tied to regression issue(s) #126896. Top-level comments frame the case as: `reported as rust-lang/rust#126896`.

## Important APIs/Data Structures
- Important declarations include `type Two` at line 6; `fn set` at line 8; `fn d` at line 13; `fn main` at line 18.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ compile-flags: -Zvalidate-mir -Zinline-mir=yes`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ compile-flags: -Zvalidate-mir -Zinline-mir=yes`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 14 (` expected generic lifetime parameter, found `'_``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
