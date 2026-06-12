# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-63677-type-alias-coherence.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are `impl Trait` lowering, coherence. It is tied to regression issue(s) #63677. Top-level comments frame the case as: `Regression test for issue #63677 - ensure that`; `coherence checking can properly handle 'impl trait'`; `in type aliases`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 7; `struct S1` at line 8; `struct S2` at line 9; `type T1` at line 11; `type T2` at line 12; `type T3` at line 13; `impl` at line 15; `impl` at line 16; `impl T3` at line 17; `fn use_t1` at line 20; `fn main` at line 24.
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
