# Research: sources/rust/tests/ui/traits/next-solver/cycles/coinduction/item-bound-via-impl-where-clause.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/coinduction/item-bound-via-impl-where-clause.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: A variation of #135246 where the cyclic bounds are part of

## Important APIs/Data Structures
- Line 8: `trait Trait`.
- Line 9: `type Proof`.
- Line 15: `trait Indir`.
- Line 27: `type Proof`.
- Line 29: `fn transmute`.
- Line 30: `fn main`.
- Line 16: `impl <L, R> Indir<L, R> for R`.
- Line 22: `impl <L, R> Trait<R> for L`.
- Line 9: associated or free item `Proof`.
- Line 27: associated or free item `Proof`.
- Line 29: associated or free item `transmute`.
- Line 30: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 30, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 32: overflow evaluating the requirement `Vec<u8>: Trait<String>``.
