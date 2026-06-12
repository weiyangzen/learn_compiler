# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-65679-inst-opaque-ty-from-val-twice.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, closure typing, occurs-check. It is tied to regression issue(s) #65679. Top-level comments frame the case as: `The concrete type referred by impl-trait-type-alias(T) is guaranteed`; `to be the same as where it occurs, whereas impl Trait's instance is location sensitive;`; `so difference assertion should not be declared on impl-trait-type-alias's instances.`.

## Important APIs/Data Structures
- Important declarations include `type T` at line 5; `fn bop` at line 13; `fn take` at line 18; `fn main` at line 20.
- Enabled unstable features include `type_alias_impl_trait`, `rustc_attrs`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
feature gates `type_alias_impl_trait`, `rustc_attrs`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
