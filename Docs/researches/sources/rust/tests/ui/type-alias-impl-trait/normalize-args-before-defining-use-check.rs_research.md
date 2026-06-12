# Research: sources/rust/tests/ui/type-alias-impl-trait/normalize-args-before-defining-use-check.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, associated types. Top-level comments frame the case as: `Regression test for trait-system-refactor-initiative#49.`.

## Important APIs/Data Structures
- Important declarations include `trait Mirror` at line 10; `type Assoc` at line 11; `impl` at line 13; `type Assoc` at line 14; `type HrAmbigAlias` at line 17; `fn ret_tait` at line 18; `fn define_hr_ambig_alias` at line 23; `type InUserType` at line 27; `fn in_user_type` at line 29; `fn main` at line 33.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@ [next] compile-flags: -Znext-solver`, `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@ [next] compile-flags: -Znext-solver`; `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
