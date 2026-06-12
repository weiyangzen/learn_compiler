# Research: sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of_misuse.rs
## Purpose
This Rust UI test exercises default trait methods in `sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of_misuse.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 6: `trait Tr0`.
- Line 10: `trait Tr1`.
- Line 11: `fn a`.
- Line 16: `trait Tr2`.
- Line 17: `fn a`.
- Line 22: `trait Tr3`.
- Line 25: `trait Tr4`.
- Line 26: `const A`.
- Line 28: `type B`.
- Line 32: `trait Tr5`.
- Line 33: `fn a`.
- Line 35: `fn b`.
- Line 40: `fn function`.
- Line 44: `struct Struct`.
- Line 46: `fn main`.
- Line 11: associated or free item `a`.
- Line 17: associated or free item `a`.
- Line 26: associated or free item `A`.
- Line 28: associated or free item `B`.
- Line 33: associated or free item `a`.
- Line 35: associated or free item `b`.
- Line 40: associated or free item `function`.
- Line 46: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 46, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 11 total.
- Diagnostic sample: `Line 4: function not found in this trait`.
- Diagnostic sample: `Line 5: function not found in this trait`.
- Diagnostic sample: `Line 9: function not found in this trait`.
- Diagnostic sample: `Line 15: malformed`.
- Diagnostic sample: `Line 21: malformed `rustc_must_implement_one_of` attribute input`.
- Diagnostic sample: `Line 26: not a function`.
- Diagnostic sample: `Line 28: not a function`.
- Diagnostic sample: `Line 33: function doesn't have a default implementation`.
