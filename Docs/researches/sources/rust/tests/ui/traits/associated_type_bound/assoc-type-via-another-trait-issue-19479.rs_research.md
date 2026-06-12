# Research: sources/rust/tests/ui/traits/associated_type_bound/assoc-type-via-another-trait-issue-19479.rs

## Purpose
Tests that it's possible to define an associated type in a trait using an associated type from type parameter bound trait in a blanket implementation.  # Context Original issue: https://github.com/rust-lang/rust/issues/19479 The file is a successful type-check/build coverage case for associated type bounds, centered on `assoc-type-via-another-trait-issue-19479` and associated type bound parsing, object bounds, and projection obligations.

## Important APIs/Data Structures
- declared items include `trait Base`, `fn dummy`, `trait AssocA`, `type X`, `fn dummy`, `trait AssocB`, `type Y`, `fn dummy`, `impl <anonymous impl>`, `type Y`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic.

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to associated type bound parsing, object bounds, and projection obligations. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `check-pass`; `Tests that it's possible to define an associated type in a trait`; `using an associated type from type parameter bound trait in a blanket implementation.`; `# Context`; `Original issue: https://github.com/rust-lang/rust/issues/19479`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 24 line(s); this report was generated from the listed source file only.
