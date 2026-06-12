# Research: sources/rust/tests/ui/type-alias-impl-trait/wf-check-definition-site.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, well-formedness. It is tied to regression issue(s) #114572. Top-level comments frame the case as: `Regression test for #114572, We were inferring an ill-formed type:`; `Opaque<'a> = Static<&'a str>, vs`; `Opaque<'a> = Static<&'static str>.`.

## Important APIs/Data Structures
- Important declarations include `struct Static` at line 14; `type OpaqueRet` at line 16; `fn test_return` at line 18; `fn test_rpit` at line 22; `type OpaqueAssign` at line 26; `fn test_assign` at line 28; `trait RefAt` at line 34; `struct Ref` at line 35; `type OpaqueRef` at line 36; `fn test_trait` at line 38; `fn main` at line 42.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
