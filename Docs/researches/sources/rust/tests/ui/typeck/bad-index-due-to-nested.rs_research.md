# Research: sources/rust/tests/ui/typeck/bad-index-due-to-nested.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery.

## Important APIs/Data Structures
- Important declarations include `struct HashMap` at line 9; `impl` at line 11; `type Output` at line 16; `fn index` at line 18; `fn index` at line 23; `fn main` at line 31.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::hash::Hash`, `std::marker::PhantomData`, `std::ops::Index`; UI-test directives `@ revisions: current next`, `@[next] compile-flags: -Znext-solver`, `@ ignore-compare-mode-next-solver (explicit revisions)`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@[next] compile-flags: -Znext-solver`; `@ ignore-compare-mode-next-solver (explicit revisions)`.
- Inline diagnostic signal: error=4.
- Representative annotations: error at line 25 (`the trait bound `K: Hash` is not satisfied`); error at line 26 (`the trait bound `V: Copy` is not satisfied`); error at line 27 (`mismatched types`); error at line 28 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
