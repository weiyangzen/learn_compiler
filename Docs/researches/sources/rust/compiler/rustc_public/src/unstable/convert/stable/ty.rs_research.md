# Research: sources/rust/compiler/rustc_public/src/unstable/convert/stable/ty.rs

## Purpose

`stable/ty.rs` converts rustc type-system structures into stable `rustc_public::ty` and related MIR enum representations.

## Important APIs and Data Structures

- Converts aliases, existential predicates, trait refs, terms, pointer coercions, ADT kinds, fields, generic args, binders, function signatures, bound variable kinds, scalar type enums, `Ty`, `TyKind`, patterns, type constants, trait defs, generics, predicates, clauses, closure kind, regions, instances, variance, movability, extern ABI, foreign modules, associated items, RPITIT data, discriminants, and vtable entries.
- Stable handles are allocated with `Tables` for types, defs, spans, consts, instances, and opaque definitions.
- Constant conversion materializes value-tree constants into stable allocations through `alloc::new_allocation`.

## Control Flow

Each `Stable` impl pattern-matches a rustc type structure and recursively converts nested values. `Ty<'tcx>` itself is interned as a stable `Ty` handle, while `TyKind` exposes the structural form. Binders copy converted bound vars and skip the binder for values. Predicates and clauses are lowered into the stable predicate enum family. Regions and instances classify rustc variants into the stable representation.

## Dependencies

The file depends on `rustc_middle::{ty, mir}`, `rustc_public_bridge::Tables`, `CompilerCtxt`, stable type definitions, allocation helpers, and generic `Stable` impls from the conversion root.

## Integration Points

This is the primary conversion layer behind `Ty::kind()`, generic queries, trait declarations, impl metadata, associated items, vtable entries, and stable MIR fields that refer to types or predicates.

## Risks

Coverage is incomplete: unsafe binders, coroutine closures, aliases, some const kinds, `NormalizesTo`, host effects, unstable features, placeholders, inference, errors, and several bound/region cases are `todo!`, `unimplemented!`, or `unreachable!`. The file must remain synchronized with fast-moving rustc type enums. Some stable data is intentionally lossy, such as opaque or printable-only details.

## Test and Build Signals

Strong signals include building against current rustc, converting primitives, ADTs, fn pointers, closures, coroutines, dynamic trait objects, generics, predicates, regions, const values, foreign modules, associated items, and vtable entries. Regression tests should cover unsupported rustc variants to detect accidental reachability.
