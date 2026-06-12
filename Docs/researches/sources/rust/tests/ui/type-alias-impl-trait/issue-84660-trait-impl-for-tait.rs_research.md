# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-84660-trait-impl-for-tait.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering. It is tied to regression issue(s) #84660, #86411, #76202. Top-level comments frame the case as: `Regression test for issues #84660 and #86411: both are variations on #76202.`; `Tests that we don't ICE when we have an opaque type appearing anywhere in an impl header.`.

## Important APIs/Data Structures
- Important declarations include `trait Foo` at line 8; `impl Foo` at line 9; `type Bar` at line 10; `fn _defining_use` at line 12; `trait TraitArg` at line 14; `fn f` at line 15; `impl TraitArg` at line 18; `fn f` at line 19; `fn main` at line 24.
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
