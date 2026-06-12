# Research: sources/rust/tests/ui/traits/impl-method-mismatch.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-method-mismatch.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Cannot have a larger effect than the trait:

## Important APIs/Data Structures
- Line 3: `trait Mumbo`.
- Line 4: `fn jumbo`.
- Line 9: `fn jumbo`.
- Line 10: `type for`.
- Line 15: `fn main`.
- Line 7: `impl Mumbo for usize`.
- Line 4: associated or free item `jumbo`.
- Line 15: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 15, where the fixture instantiates the relevant obligations.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ dont-require-annotations: NOTE`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 10: method `jumbo` has an incompatible type for trait`.
- Diagnostic sample: `Line 11: expected signature `fn`.
- Diagnostic sample: `Line 12: found signature `unsafe fn`.
