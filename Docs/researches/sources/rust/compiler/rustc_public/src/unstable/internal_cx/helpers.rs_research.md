# Research: sources/rust/compiler/rustc_public/src/unstable/internal_cx/helpers.rs

## Purpose

`helpers.rs` declares small helper traits that abstract rustc constructor functions with names that overlap across contexts.

## Important APIs and Data Structures

- `ExistentialProjectionHelpers::new_from_args` builds `ty::ExistentialProjection`.
- `ExistentialTraitRefHelpers::new_from_args` builds `ty::ExistentialTraitRef`.
- `TraitRefHelpers::new_from_args` builds `ty::TraitRef`.

## Control Flow

This file only defines trait signatures. Implementations in `internal_cx/mod.rs` call rustc constructors using the active `TyCtxt`.

## Dependencies

The helpers depend on `rustc_middle::ty` and `rustc_span::def_id::DefId`.

## Integration Points

`convert/internal.rs` imports these helper traits when converting stable existential projections, existential trait refs, and trait refs back to rustc internal structures.

## Risks

The traits are narrow but directly mirror rustc constructor signatures. Rustc API signature changes will require synchronized updates in both this file and its impls.

## Test and Build Signals

Build signals verify signatures remain valid. Conversion tests for trait refs, existential trait refs, and existential projections exercise these helpers indirectly.
