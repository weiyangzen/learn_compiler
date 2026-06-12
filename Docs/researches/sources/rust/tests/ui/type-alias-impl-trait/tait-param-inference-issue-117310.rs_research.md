# Research: sources/rust/tests/ui/type-alias-impl-trait/tait-param-inference-issue-117310.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are inference, borrowing or adjustment behavior. It is tied to regression issue(s) #117310.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 8; `impl` at line 9; `impl` at line 10; `type TaitSized` at line 12; `fn def_tait1` at line 14; `type TaitCopy` at line 16; `fn def_tait2` at line 18; `fn impl_trait` at line 20; `fn test` at line 22; `fn main` at line 30.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::ops::Deref`; feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
