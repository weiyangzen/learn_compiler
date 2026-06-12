# Research: sources/rust/tests/ui/type-alias-impl-trait/type-alias-impl-trait2.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. Top-level comments frame the case as: `single definition`; `two definitions`; `param names should not have an effect!`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 8; `type Foo` at line 18; `fn foo` at line 21; `type Bar` at line 26; `fn bar1` at line 29; `fn bar2` at line 34; `type MyIter` at line 38; `fn my_iter` at line 41; `fn my_iter2` at line 46; `fn my_iter3` at line 52; `fn my_iter4` at line 58; `type MyOtherIter` at line 63; `fn my_other_iter` at line 66; `trait Trait` at line 70; 5 additional item declarations.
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
