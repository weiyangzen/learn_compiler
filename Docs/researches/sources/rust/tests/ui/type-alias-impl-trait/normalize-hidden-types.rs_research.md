# Research: sources/rust/tests/ui/type-alias-impl-trait/normalize-hidden-types.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, trait objects, const generics or const contexts. It is tied to regression issue(s) #112691. Top-level comments frame the case as: `Regression test for #112691`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 11; `type Gat` at line 12; `impl Trait` at line 15; `type Gat` at line 16; `fn dyn_hoops` at line 19; `type Opaque` at line 25; `fn define` at line 27; `type Opaque` at line 34; `fn define_1` at line 36; `fn define_2` at line 38; `type Opaque` at line 43; `fn define` at line 45; `type Opaque` at line 54; `fn define` at line 56; 1 additional item declarations.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Looping constructs are present and may affect break-value typing, iterator lookup, or divergence handling.

## Dependencies
imports `super::*`; feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@ [next] compile-flags: -Znext-solver`, `@ [next] check-pass`, `@ [current] known-bug: #112691`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@ [next] compile-flags: -Znext-solver`; `@ [next] check-pass`; `@ [current] known-bug: #112691`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
