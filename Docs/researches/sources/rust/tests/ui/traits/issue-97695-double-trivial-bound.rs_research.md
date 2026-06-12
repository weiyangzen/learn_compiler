# Research: sources/rust/tests/ui/traits/issue-97695-double-trivial-bound.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-97695-double-trivial-bound.rs`. Its expected harness mode is build-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 4: `trait Associate`.
- Line 5: `type Associated`.
- Line 8: `struct Wrap`.
- Line 12: `trait Create`.
- Line 13: `fn create`.
- Line 16: `fn oh_no`.
- Line 24: `fn main`.
- Line 5: associated or free item `Associated`.
- Line 13: associated or free item `create`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Zinline-mir --emit=mir`.
- Harness directive: `//@ build-pass`.
- Inferred test mode: `build-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
