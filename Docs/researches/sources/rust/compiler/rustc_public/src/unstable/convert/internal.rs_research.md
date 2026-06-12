# Research: sources/rust/compiler/rustc_public/src/unstable/convert/internal.rs

## Purpose

`internal.rs` implements the unstable reverse conversion path from `rustc_public` stable constructs back into rustc internal types through the `RustcInternal` trait.

## Important APIs and Data Structures

- `RustcInternal` impls cover crate IDs, `DefId`, `GenericArgs`, `GenericArgKind`, `Region`, `Ty`, `TyConst`, `Pattern`, `RigidTy`, scalar type enums, MIR places/operators, `FnSig`, variants, constants, mono items, instances, binders, existential predicates, trait refs, ABI, safety, constness, asyncness, spans, and layouts.
- `Tables<BridgeTys>` is used to recover interned rustc values for stable handles such as `Ty`, `TyConst`, `MirConst`, `Instance`, `AllocId`, `Span`, and `Layout`.
- `InternalCx` supplies allocation/list constructors and helper methods such as erased lifetimes, ADT lookup, and bound variable list construction.

## Control Flow

Each impl pattern-matches the stable enum or wrapper and builds the corresponding rustc enum, often recursively calling `internal` on nested values. Handle-like stable values are resolved through `Tables`, while list-like values use `InternalCx` collection helpers so the result has the correct rustc arena lifetime.

Regions are intentionally collapsed to erased lifetimes. MIR constants are recovered from the bridge table and lifted into the requested `TyCtxt`. Binders rebuild rustc binders with converted bound variable metadata.

## Dependencies

The file depends on `rustc_middle::ty`, `rustc_middle::mir`, `rustc_abi`, `rustc_hir`, bridge tables, stable MIR/type definitions, and helper traits from `unstable/internal_cx`.

## Integration Points

This is the back edge for callers that need to pass stable IR values into unstable rustc APIs. It complements the `stable/*` conversion modules and relies on the same bridge table identity map populated during stable conversion.

## Risks

The conversion is explicitly incomplete. `MonoItem::GlobalAsm` is `unimplemented!`, regions are lossy because they become erased, and several conversions assume that a stable handle was originally interned in `Tables`. Missing table entries or stale handles will panic through indexing or lifting. Pattern range conversion currently ignores the stable `include_end` flag.

## Test and Build Signals

Signals include compiling the unstable conversion module, round-tripping representative types and constants through `Stable` then `RustcInternal`, checking erased-region behavior, and exercising MIR places, binders, trait refs, and ABI conversions against rustc APIs that require internal values.
