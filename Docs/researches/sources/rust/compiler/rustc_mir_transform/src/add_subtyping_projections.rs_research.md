# Research: sources/rust/compiler/rustc_mir_transform/src/add_subtyping_projections.rs

## Purpose
This pass makes implicit subtyping in assignments explicit by inserting a temporary and a `CastKind::Subtype` cast when the assignment destination and rvalue types differ after region erasure.

## Important APIs/data structures
`Subtyper` implements `crate::MirPass`. `SubTypeChecker` is a `MutVisitor` that owns a `MirPatch`, the `TyCtxt`, and a reference to local declarations. It relies on `Rvalue::is_generic_reborrow`, local declaration flags such as `is_deref_temp`, `tcx.erase_and_anonymize_regions`, and `Rvalue::Cast(CastKind::Subtype, ..)`.

## Control flow
The visitor inspects each assignment. It skips generic reborrows and compiler-created deref temps. It computes the destination place type and rvalue type, erases/anonymizes regions on both, and if they differ, creates a temp of the rvalue type. It inserts the original rvalue into that temp and rewrites the original assignment rvalue into a subtype cast from the temp to the destination type. After visiting all blocks, the patch is applied.

## Dependencies
The pass depends on MIR mutation visitor infrastructure, `MirPatch`, and rustc type-context region-erasure helpers.

## Integration points
It is required and operates over all basic blocks with `as_mut_preserves_cfg`, so it changes statements without changing terminator edges. It prepares MIR for later phases and validators that expect subtype conversions to be represented explicitly instead of encoded as mismatched assignment types.

## Risks
The pass clones rvalues, so it must only run where duplicating the rvalue into a new inserted assignment and replacing the old location is semantically the patcher's intended before-location insertion. Incorrectly handling generic reborrows or deref temps could introduce unnecessary casts or validation failures. Region erasure is essential; without it the validator may report free-region mismatches.

## Test/build signals
MIR validation should confirm that assignments no longer have mismatched erased types except through `CastKind::Subtype`. Tests with reborrows, variance-sensitive lifetimes, deref temps, and generic regions are the most useful signals.
