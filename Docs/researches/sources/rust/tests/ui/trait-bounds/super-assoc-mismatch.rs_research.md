# Research: sources/rust/tests/ui/trait-bounds/super-assoc-mismatch.rs

## Purpose
This source is a negative diagnostic coverage case for trait-bound diagnostics, centered on `super-assoc-mismatch` and trait predicate parsing, well-formedness, selection, and diagnostic suggestions.

## Important APIs/Data Structures
- declared items include `trait Super`, `type Assoc`, `impl Super`, `type Assoc`, `trait Sub`, `trait BoundOnSelf`, `impl BoundOnSelf`, `trait BoundOnParam`, `impl BoundOnParam`, `trait BoundOnAssoc`, `type Assoc`, `impl BoundOnAssoc`, ....

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point expected-error annotations pin 6 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=6.
- diagnostic examples: `ERROR: the trait bound `(): Sub` is not satisfied`; `ERROR: the trait bound `(): Sub` is not satisfied`; `ERROR: the trait bound `(): Sub` is not satisfied`; `ERROR: the trait bound `(): Sub` is not satisfied`; `ERROR: the trait bound `(): Sub` is not satisfied`.
- Source size: 60 line(s); this report was generated from the listed source file only.
