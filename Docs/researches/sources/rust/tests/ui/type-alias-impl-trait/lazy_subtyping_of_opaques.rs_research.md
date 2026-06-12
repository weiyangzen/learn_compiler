# Research: sources/rust/tests/ui/type-alias-impl-trait/lazy_subtyping_of_opaques.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, closure typing. It is tied to regression issue(s) #124891. Top-level comments frame the case as: `! This test used to ICE rust-lang/rust#124891`; `! because we added an assertion for catching cases where opaque types get`; `! registered during the processing of subtyping predicates.`.

## Important APIs/Data Structures
- Important declarations include `type Tait` at line 7; `fn reify_as_tait` at line 10; `struct Thunk` at line 17; `impl` at line 19; `fn new` at line 20; `trait ContFn` at line 28; `impl` at line 30; `fn main` at line 32.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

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
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 11 (` expected a `FnOnce()` closure, found `()``); error at line 13 (` mismatched types`); error at line 14 (` expected a `FnOnce()` closure, found `()``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
