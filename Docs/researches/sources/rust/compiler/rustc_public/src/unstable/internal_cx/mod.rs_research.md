# Research: sources/rust/compiler/rustc_public/src/unstable/internal_cx/mod.rs

## Purpose

`internal_cx/mod.rs` implements the `InternalCx` abstraction for `TyCtxt` and wires helper traits used by reverse conversion from stable IR to rustc internals.

## Important APIs and Data Structures

- Reexports `helpers::*`.
- Implements `ExistentialProjectionHelpers`, `ExistentialTraitRefHelpers`, and `TraitRefHelpers` for every `T: InternalCx`.
- Implements `InternalCx<'tcx>` for `TyCtxt<'tcx>`, exposing lifting, argument/list builders, pattern builders, erased lifetimes, place element lists, ADT lookup, and pattern list creation.

## Control Flow

Helper impls call rustc `new_from_args` constructors with `self.tcx()`. The `TyCtxt` impl delegates each `InternalCx` method to the corresponding `TyCtxt` method or field, preserving the `'tcx` arena lifetime required by rustc internals.

## Dependencies

The module depends on `rustc_middle::{mir, ty}`, `rustc_middle::ty::{List, Ty, TyCtxt}`, and the `InternalCx` trait declared in `unstable/mod.rs`.

## Integration Points

`convert/internal.rs` uses this module whenever stable values must be rebuilt as rustc values with valid arena ownership and interned lists.

## Risks

This is unstable glue over internal rustc APIs. Any change to rustc list constructors, region storage, or trait-ref construction can break conversion. The trait abstraction hides direct `TyCtxt` calls but does not make them semver-stable.

## Test and Build Signals

Build validates API compatibility. Runtime signals come from reverse conversions of generic args, binders, dynamic trait predicates, tuple/type lists, MIR places, ADTs, and patterns.
