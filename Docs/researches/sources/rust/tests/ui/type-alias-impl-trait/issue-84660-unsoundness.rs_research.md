# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-84660-unsoundness.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization. It is tied to regression issue(s) #84660. Top-level comments frame the case as: `Another example from issue #84660, this time weaponized as a safe transmute: an opaque type in an`; `impl header being accepted was used to create unsoundness.`.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 10; `impl Foo` at line 11; `type Bar` at line 12; `fn _defining_use` at line 14; `trait Trait` at line 16; `type Out` at line 17; `fn convert` at line 18; `impl` at line 21; `type Out` at line 22; `fn convert` at line 24; `impl` at line 31; `type Out` at line 33; `fn convert` at line 34; `fn transmute` at line 39; 1 additional item declarations.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@[next] compile-flags: -Znext-solver`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`.
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 25 (` type annotations needed`); error at line 26 (` item does not constrain `Bar::{opaque#0}``); error at line 32 (` conflicting implementations of trait`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
