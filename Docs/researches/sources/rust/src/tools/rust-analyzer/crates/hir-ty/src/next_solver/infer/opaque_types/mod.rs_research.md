# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/opaque_types/mod.rs

## Purpose
This module exposes opaque-type inference support for the next solver. It defines the hidden-type wrapper and the inference-context method for registering hidden types in opaque storage.

## Important APIs and Data Structures
- `OpaqueHiddenType` stores the inferred hidden `Ty` for an opaque type key and derives type visiting/folding.
- `OpaqueTypeStorage` and `OpaqueTypeTable` are re-exported from the `table` submodule.
- `InferCtxt::register_hidden_type_in_storage` inserts or updates a hidden type in undo-logged opaque storage.

## Control Flow
The registration method borrows the inference context inner state mutably, obtains an `OpaqueTypeTable` with undo logging, and delegates to `register`. It returns the previous hidden type if the same opaque key had already been registered.

## Dependencies
The file depends on `macros::{TypeFoldable, TypeVisitable}`, local `OpaqueTypeKey`, `Ty`, `InferCtxt`, and the sibling `table` module.

## Integration Points
Opaque type registration is used by solver and inference paths that discover hidden types for `impl Trait`. Canonical query response instantiation also carries opaque constraints back into the caller.

## Risks
This method does not itself check item bounds or emit constraints; callers must ensure those validations happen elsewhere. Re-registering a key replaces the stored hidden type and returns the previous type, so callers need to treat duplicate definitions intentionally.

## Test and Build Signals
Signals include opaque hidden type registration, duplicate/replacement behavior, snapshot rollback of opaque changes, and canonical query responses that include new opaque constraints.
