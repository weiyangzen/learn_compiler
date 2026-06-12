# Research: sources/rust/tests/ui/traits/alias/object-wf.rs

## Purpose
This source is a successful type-check/build coverage case for trait aliases, centered on `object-wf` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `trait Obj`, `trait _0`, `trait _1`, `fn _f0`, `fn _f1`, `trait _2`, `fn _f2`, `trait _3`, `fn _f3`, `trait _4`, `trait _5`, `trait _6`, ....
- unstable features: `trait_alias`.
- imports/crates: `use std::marker::Unpin;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic.

## Dependencies
- source imports/crates: `use std::marker::Unpin;`.
- feature gates: `trait_alias`.

## Integration Points
- This report should be read as a leaf UI test tied to trait-alias parsing, expansion, object use, and obligation assembly. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 85 line(s); this report was generated from the listed source file only.
