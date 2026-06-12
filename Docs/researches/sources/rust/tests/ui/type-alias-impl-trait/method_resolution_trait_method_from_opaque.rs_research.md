# Research: sources/rust/tests/ui/type-alias-impl-trait/method_resolution_trait_method_from_opaque.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization. Top-level comments frame the case as: `! This test demonstrates how method calls will attempt to unify an opaque type with a reference`; `! if the method takes &self as its argument. This is almost never what is desired, as the user`; `! would like to have method resolution happen on the opaque type instead of inferring the hidden`.

## Important APIs/Data Structures
- Important declarations include `struct Foo` at line 13; `type Tait` at line 17; `impl Foo` at line 19; `fn new` at line 21; `fn foo` at line 26; `fn main` at line 33.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@[next] compile-flags: -Znext-solver`.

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
- Directives: `@ revisions: current next`; `@[next] compile-flags: -Znext-solver`.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 27 (` item does not constrain`); error at line 29 (` type annotations needed`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
