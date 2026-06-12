# Research: sources/rust/tests/ui/type-alias-impl-trait/split-paths-may-dangle.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. It is tied to regression issue(s) #146045. Top-level comments frame the case as: `Regression test for issue #146045 - ensure that the TAIT SplitPaths does not`; `require the borrowed string to be live.`.

## Important APIs/Data Structures
- Important declarations include `fn repro` at line 6; `fn main` at line 11.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
UI-test directives `@ check-pass`, `@ edition:2015`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- The main risk is accidentally broadening or narrowing the type-checking scenario so it no longer exercises the intended compiler path.

## Test/Build Signals
- Directives: `@ check-pass`; `@ edition:2015`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
