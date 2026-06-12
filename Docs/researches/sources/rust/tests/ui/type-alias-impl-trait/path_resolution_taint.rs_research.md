# Research: sources/rust/tests/ui/type-alias-impl-trait/path_resolution_taint.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, trait objects, const generics or const contexts. It is tied to regression issue(s) #131298. Top-level comments frame the case as: `! This test used to ICE #131298`.

## Important APIs/Data Structures
- Important declarations include `fn dyn_hoops` at line 5; `type Opaque` at line 10; `fn define` at line 12; `fn main` at line 16.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Looping constructs are present and may affect break-value typing, iterator lookup, or divergence handling. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 6 (` cannot find trait `Captures` in this scope`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
