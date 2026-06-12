# Research: sources/rust/compiler/rustc_infer/src/infer/unify_key.rs

## Purpose
This file defines unification keys and values for region and const inference variables. It specifies how unknowns and known values merge, including universe nameability checks.

## Important APIs/Data Structures
`RegionVariableValue` stores either a known region or an unknown universe. `RegionVidKey` is the region unification key, and `RegionUnificationError` represents failed region value merging. `ConstVariableOrigin` carries diagnostics for const variables. `ConstVariableValue` stores known consts or unknown origin/universe pairs. `ConstVidKey` is the const unification key.

## Control Flow
Region unification rejects merging two known regions directly, accepts known/unknown only if the unknown's universe can name the known universal region, and merges two unknowns by keeping the minimum universe. Const unification treats known-known merging as a bug, prefers known over unknown, and merges unknowns by preserving one origin and the minimum universe. Key implementations map compiler vids to union-find indices.

## Dependencies
The file depends on `rustc_data_structures::unify`, region/const types from `rustc_middle::ty`, spans and `DefId` for origins, and `bug!` for invalid unification states.

## Integration Points
`RegionConstraintStorage` uses `RegionVidKey` for opportunistic region equality and known-region probing. `InferCtxtInner` const unification storage uses `ConstVidKey`, while generalization and snapshot fudging inspect `ConstVariableValue`.

## Risks
Region known values are expected to be universal regions, not `ReVar` or bound regions; violating that assumption panics. Universe checks are central to soundness. Const known-known cases must be structurally related by callers before reaching this table.

## Test/Build Signals
Signals include region equality and placeholder universe tests, generic const inference tests, rollback tests for const and region variables, and full `rustc_infer` compilation.
