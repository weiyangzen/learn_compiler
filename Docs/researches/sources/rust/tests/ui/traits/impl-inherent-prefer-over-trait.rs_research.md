# Research: sources/rust/tests/ui/traits/impl-inherent-prefer-over-trait.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-inherent-prefer-over-trait.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Inherent impls should be preferred over trait ones.

## Important APIs/Data Structures
- Line 3: `struct Foo`.
- Line 5: `trait Trait`.
- Line 6: `fn bar`.
- Line 9: `trait ones`.
- Line 11: `fn bar`.
- Line 15: `fn baz`.
- Line 19: `fn bar`.
- Line 22: `fn main`.
- Line 10: `impl Foo`.
- Line 14: `impl dyn Trait`.
- Line 18: `impl Trait for Foo`.
- Line 6: associated or free item `bar`.
- Line 11: associated or free item `bar`.
- Line 15: associated or free item `baz`.
- Line 19: associated or free item `bar`.
- Line 22: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 6: method `bar` is never used`.
