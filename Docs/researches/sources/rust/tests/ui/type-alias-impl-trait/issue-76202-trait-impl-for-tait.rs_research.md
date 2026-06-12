# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-76202-trait-impl-for-tait.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. It is tied to regression issue(s) #76202. Top-level comments frame the case as: `Regression test for issue #76202`; `Tests that we don't ICE when we have a trait impl on a TAIT.`; `Ok because i32 does not implement Dummy,`.

## Important APIs/Data Structures
- Important declarations include `trait Dummy` at line 10; `impl Dummy` at line 11; `type F` at line 12; `fn f` at line 14; `trait Test` at line 16; `fn test` at line 17; `impl Test` at line 20; `fn test` at line 21; `impl Test` at line 26; `fn test` at line 27; `trait Dummy2` at line 30; `impl Dummy2` at line 31; `type F2` at line 33; `fn f2` at line 35; 1 additional item declarations.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@[next] compile-flags: -Znext-solver`, `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@ ignore-compare-mode-next-solver (explicit revisions)`; `@[next] compile-flags: -Znext-solver`; `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
