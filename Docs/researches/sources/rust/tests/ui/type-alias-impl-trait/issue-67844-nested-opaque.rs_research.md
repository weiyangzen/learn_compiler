# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-67844-nested-opaque.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, associated types. It is tied to regression issue(s) #67844. Top-level comments frame the case as: `Regression test for issue #67844`; `Ensures that we properly handle nested TAIT occurrences`; `with generic parameters`.

## Important APIs/Data Structures
- Important declarations include `trait WithAssoc` at line 8; `type AssocType` at line 9; `trait WithParam` at line 12; `type Return` at line 14; `struct MyParam` at line 16; `impl` at line 17; `struct MyStruct` at line 19; `impl WithAssoc` at line 21; `type AssocType` at line 22; `fn my_fun` at line 26; `fn my_other_fn` at line 30; `fn main` at line 34.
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

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
