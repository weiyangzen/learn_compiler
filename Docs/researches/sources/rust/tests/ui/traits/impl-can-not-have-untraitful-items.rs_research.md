# Research: sources/rust/tests/ui/traits/impl-can-not-have-untraitful-items.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-can-not-have-untraitful-items.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 1: `trait A`.
- Line 4: `const BAR`.
- Line 5: `type Baz`.
- Line 6: `fn foo`.
- Line 9: `fn main`.
- Line 3: `impl A for isize`.
- Line 4: associated or free item `BAR`.
- Line 5: associated or free item `Baz`.
- Line 6: associated or free item `foo`.
- Line 9: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 9, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 4: const `BAR` is not a member of trait `A``.
- Diagnostic sample: `Line 5: type `Baz` is not a member of trait `A``.
- Diagnostic sample: `Line 6: method `foo` is not a member of trait `A``.
