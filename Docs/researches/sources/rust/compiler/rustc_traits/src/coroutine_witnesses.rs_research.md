# Research: sources/rust/compiler/rustc_traits/src/coroutine_witnesses.rs

## Purpose
This file computes hidden witness types for coroutines so trait bounds can be checked against coroutine state while replacing erased regions with existential bound regions.

## Important APIs/Data Structures
The main provider is `coroutine_hidden_types`, returning an `EarlyBinder<Binder<CoroutineWitnessTypes>>`. It also computes `ArgOutlivesPredicate` assumptions for the hidden types.

## Control Flow
The provider reads `tcx.mir_coroutine_witnesses(def_id)`, filters out fields marked `ignore_for_traits`, folds each erased region into a fresh bound region, and stores corresponding bound variable kinds. `compute_assumptions` replaces escaping bound vars, registers `WellFormed` obligations for each bound type, evaluates them, extracts region obligations/assumptions/constraints, opportunistically resolves regions, and keeps non-infer outlives constraints.

## Dependencies
It depends on `TyCtxtInferExt`, canonical region constraint conversion, `OpportunisticRegionResolver`, `ObligationCtxt`, `fold_regions`, and `with_replaced_escaping_bound_vars`.

## Integration Points
`rustc_traits::provide` installs it as `p.coroutine_hidden_types`. Auto trait and trait-bound checking for coroutine state consume these witness types and assumptions.

## Risks
The code asserts all folded regions are `ReErased`, so unexpected region forms indicate upstream layout changes. Dropping errors from obligation evaluation means the query extracts assumptions opportunistically; changes in WF behavior can alter hidden outlives assumptions.

## Test/Build Signals
Relevant tests are coroutine, async, async-generator, and auto-trait tests involving captured references. Build signals include successful MIR coroutine witness generation and absence of higher-ranked hidden-type region ICEs.
