# Research: sources/rust-bindgen/bindgen/ir/analysis/has_vtable.rs

## Purpose

This file computes whether IR items have a C++ vtable and distinguishes whether the vtable pointer lives in the item itself or in a base class. Bindgen uses this information for layout, sizedness, and trait decisions.

## Important APIs/Data Structures

- `HasVtableResult` is a three-level lattice: `No`, `SelfHasVtable`, and `BaseHasVtable`.
- `HasVtableAnalysis<'ctx>` implements `MonotoneFramework<Node = ItemId, Output = HashMap<ItemId, HasVtableResult>>`.
- `have_vtable` stores only non-`No` results.
- `HasVtable` is a lookup trait for codegen-time queries `has_vtable` and `has_vtable_ptr`.

## Control Flow

The analysis starts with allowlisted items. Aliases, template aliases, resolved type references, and references forward the current result from their inner type. Compound types start at `No`, join `SelfHasVtable` if the parser saw an own virtual method, and join `BaseHasVtable` if any base member type is already in the vtable map. Template instantiations forward from the template definition.

`insert` ignores `No` and monotonically upgrades stored results. Changed nodes requeue dependents through edges limited to type references, base members, and template declarations.

## Dependencies

The file depends on `BindgenContext`, `ItemId`, `TypeKind`, traversal `EdgeKind`, and the shared monotone framework. It also uses local `Entry`/`HashMap` aliases and standard `cmp`/bit-or traits.

## Integration Points

`SizednessAnalysis` uses `has_vtable_ptr` to mark types with explicit vtable pointers as non-zero-sized. `CannotDerive` uses the `HasVtable` trait to suppress `Default` derivation for compounds with vtables. The analysis relies on `CompInfo::has_own_virtual_method` and base member lists created during compound parsing.

## Risks

- Base vtable detection checks whether any base type has a vtable entry but does not preserve whether the base's result was self or inherited; the output only records that this item's vtable is base-derived.
- Template instantiations inherit only from the template definition, not from template arguments.
- The TODO about deriving from template type parameters indicates known limitations around virtual behavior through generic bases.

## Test/Build Signals

No local unit tests are present. Validation should come from bindgen tests covering C++ virtual methods, virtual destructors, virtual bases, aliases/references to polymorphic types, and template instantiations. Generated layout and derive behavior are the key observable signals.
