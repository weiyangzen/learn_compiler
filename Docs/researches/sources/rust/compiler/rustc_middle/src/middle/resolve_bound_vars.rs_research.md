# Research: sources/rust/compiler/rustc_middle/src/middle/resolve_bound_vars.rs

## Purpose
This file defines query data structures produced by lifetime and bound-variable name resolution for later type checking.

## Important APIs/Data Structures
`ResolvedArg` classifies a named lifetime or bound variable use as `'static`, early-bound, late-bound with de Bruijn index and index, free, or error. `Set1<T>` is a small ambiguity detector that can be empty, one value, or many values. `ObjectLifetimeDefault` records object lifetime fallback as empty, static, ambiguous, or a parameter. `ResolveBoundVars<'tcx>` stores maps from HIR local ids to resolved args, late-bound variable lists, and captured lifetimes for opaque types.

## Control Flow
`Set1::insert` is the only behavioral method: empty becomes one value, reinserting the same value keeps it one, and inserting a distinct value changes the state to `Many`.

## Dependencies
The module depends on sorted maps, HIR local ids, local and external def ids, `ErrorGuaranteed`, `ty::DebruijnIndex`, and `ty::BoundVariableKind`.

## Integration Points
Name resolution fills `ResolveBoundVars`; type checking and opaque type handling consume it to understand how lifetime names and late-bound type/const variables are bound. `ObjectLifetimeDefault` feeds trait-object lifetime elision rules.

## Risks
Incorrect de Bruijn indices or late-bound indices can misbind lifetimes and produce unsound or confusing type errors. `Set1::Many` only records ambiguity, not the conflicting values, so diagnostics must preserve detail elsewhere if needed. Error states must carry `ErrorGuaranteed` to avoid duplicate diagnostics.

## Test/Build Signals
Higher-ranked lifetime tests, trait object lifetime default tests, opaque type captured lifetime tests, ambiguity diagnostics, and erroneous lifetime resolution cases validate the structures. Encoding/stable-hashing derives support query persistence.
