# Research: sources/rust/compiler/rustc_const_eval/src/interpret/visitor.rs

## Purpose

`visitor.rs` defines the generic recursive traversal framework for interpreter values. It walks values by layout, dispatches special cases such as dyn traits and `Box`, and lets concrete visitors override leaf, field, variant, union, and box behavior.

## Important APIs/Data Structures

- `ValueVisitor<'tcx, M>` is parameterized by a `Machine` and an associated projectable value type `V`.
- Required hook: `ecx()` returns the owning `InterpCx`.
- Overridable hooks include `read_discriminant`, `visit_value`, `visit_union`, `visit_box`, `visit_field`, and `visit_variant`.
- `walk_value` is the core traversal routine and is intended not to be overridden.

## Control Flow

`visit_value` defaults to `walk_value`. `walk_value` examines the type kind first: dyn objects are unpacked to their concrete vtable type, `Box` is manually peeled through `Unique` and `NonNull` to expose the raw pointer while still visiting the allocator field, and non-normalized type variables produce `TooGeneric`. It then traverses primitive, union, arbitrary-field, and array field shapes, and finally reads enum discriminants for multi-variant layouts and recurses into the selected variant.

## Dependencies

The visitor relies on interpreter projection APIs, discriminant reading, dyn-trait unpacking from `traits.rs`, MIR layout metadata from `rustc_abi`, and type categories from `rustc_middle::ty`.

## Integration Points

Concrete users include `ValidityVisitor` and any interpreter analysis that needs a uniform view of nested runtime values without duplicating layout walking logic.

## Risks

The `Box` special case encodes assumptions about library layout: two fields in `Box`, `Unique`, `NonNull`, and a `PhantomData` field. Changes to those definitions require updates here. The traversal also assumes layouts are normalized and can panic or return `TooGeneric` on unexpected type kinds.

## Test/Build Signals

Signals are compiler tests that validate boxed values, dyn trait objects, arrays/slices, enums, unions, and nested aggregates. Debug assertions around `Box` field counts and layout projection failures are early indicators of drift.
