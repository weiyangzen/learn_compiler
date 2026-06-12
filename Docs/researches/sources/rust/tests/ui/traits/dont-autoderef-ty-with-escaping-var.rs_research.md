# Research: sources/rust/tests/ui/traits/dont-autoderef-ty-with-escaping-var.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/dont-autoderef-ty-with-escaping-var.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: issue:113951

## Important APIs/Data Structures
- Line 3: `trait Foo`.
- Line 5: `trait RefFoo`.
- Line 6: `fn ref_foo`.
- Line 13: `fn ref_foo`.
- Line 16: `fn coerce_lifetime2`.
- Line 19: `trait bound`.
- Line 22: `fn main`.
- Line 9: `impl <T> RefFoo<T> for T`.
- Line 6: associated or free item `ref_foo`.
- Line 13: associated or free item `ref_foo`.
- Line 16: associated or free item `coerce_lifetime2`.
- Line 22: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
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
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 18: cannot find value `unknown` in this scope`.
- Diagnostic sample: `Line 19: the trait bound `for<'a> &'a mut Vec<&'a u32>: Foo<'static, i32>` is not satisfied`.
