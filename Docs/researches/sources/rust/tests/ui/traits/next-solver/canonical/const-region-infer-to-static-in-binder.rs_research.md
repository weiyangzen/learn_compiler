# Research: sources/rust/tests/ui/traits/next-solver/canonical/const-region-infer-to-static-in-binder.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/canonical/const-region-infer-to-static-in-binder.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 4: `struct X`.
- Line 4: `const FN`.
- Line 5: `const generic`.
- Line 6: `const generic`.
- Line 7: `type annotations`.
- Line 8: `type annotations`.
- Line 10: `fn main`.
- Line 10: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 10, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 4 total.
- Diagnostic sample: `Line 5: using function pointers as const generic parameters is forbidden`.
- Diagnostic sample: `Line 6: using function pointers as const generic parameters is forbidden`.
- Diagnostic sample: `Line 7: type annotations needed`.
- Diagnostic sample: `Line 8: type annotations needed`.
