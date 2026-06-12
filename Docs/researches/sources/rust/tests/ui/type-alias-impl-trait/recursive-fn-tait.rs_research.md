# Research: sources/rust/tests/ui/type-alias-impl-trait/recursive-fn-tait.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, closure typing, recursive types. It is tied to regression issue(s) #113326. Top-level comments frame the case as: `test for #113326`.

## Important APIs/Data Structures
- Important declarations include `type Diff` at line 4; `fn lift` at line 7; `fn add` at line 12; `fn main` at line 20.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Looping constructs are present and may affect break-value typing, iterator lookup, or divergence handling. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 16 (`cannot resolve opaque type`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
