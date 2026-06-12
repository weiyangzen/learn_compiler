# Research: sources/rust/tests/ui/type-alias-impl-trait/rpit_tait_equality_in_canonical_query_2.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization. Top-level comments frame the case as: `The canonical query Projection(<get_rpit as FnOnce>::Output = Opaque)`; `is the *only* site that defines Opaque in MIR typeck.`.

## Important APIs/Data Structures
- Important declarations include `type Opaque` at line 8; `fn get_rpit` at line 10; `fn test` at line 13; `fn query` at line 17; `fn main` at line 19.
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
