# Research: sources/rust/tests/ui/traits/issue-91949-hangs-on-recursion.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-91949-hangs-on-recursion.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Regression test for #91949.

## Important APIs/Data Structures
- Line 10: `struct Wrapped`.
- Line 12: `struct IteratorOfWrapped`.
- Line 15: `type Item`.
- Line 16: `fn next`.
- Line 21: `fn recurse`.
- Line 29: `fn main`.
- Line 14: `impl <T, I: Iterator<Item = T>> Iterator for IteratorOfWrapped<T, I>`.
- Line 15: associated or free item `Item`.
- Line 16: associated or free item `next`.
- Line 21: associated or free item `recurse`.
- Line 29: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 29, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ build-fail`.
- Harness directive: `//@ compile-flags: -Zinline-mir=no -Zwrite-long-types-to-disk=yes`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 1: overflow evaluating the requirement `<std::iter::Empty<()> as Iterator>::Item == ()``.
- Diagnostic sample: `Line 22: function cannot return without recursing`.
