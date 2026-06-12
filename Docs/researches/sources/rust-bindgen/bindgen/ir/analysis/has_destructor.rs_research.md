# Research: sources/rust-bindgen/bindgen/ir/analysis/has_destructor.rs

## Purpose

This file implements a monotone analysis that marks IR items whose represented C++ type has a destructor. Bindgen needs this for trait derivation and codegen decisions, especially because `Copy` cannot be derived for compound types with destructors.

## Important APIs/Data Structures

- `HasDestructorAnalysis<'ctx>` implements `MonotoneFramework<Node = ItemId, Output = HashSet<ItemId>>`.
- `have_destructor` is the incremental set of items known to have destructors.
- `dependencies` is a reversed edge map limited to type references, base members, fields, template arguments, and template declarations.
- `insert` records a new destructor-positive result and asserts it is not duplicated.

## Control Flow

The initial worklist is the allowlisted item set. `constrain` skips items already known to have destructors and non-type items. Aliases, template aliases, and resolved type references inherit destructor status from their referent. Compound types are positive if they have an own destructor, or, for structs, if a base member or data field type is already positive; unions do not inherit field destructor status here. Template instantiations become positive if their template definition or any template argument is positive.

When a node changes, `each_depending_on` queues reverse dependencies produced by `generate_dependencies`.

## Dependencies

The file depends on the shared analysis framework, `BindgenContext`, `ItemId`, `CompKind`, `Field`, `FieldMethods`, `TypeKind`, traversal `EdgeKind`, and local `HashMap`/`HashSet` aliases.

## Integration Points

`CannotDerive` queries destructor analysis results through `BindgenContext::lookup_has_destructor` when deciding whether `Copy` can be derived for compound types. The analysis also relies on `CompInfo::has_own_destructor`, base members, and fields populated by parsing in `comp.rs`.

## Risks

- Unions are treated differently from structs; if union destructor semantics change elsewhere, this analysis can become inconsistent with codegen.
- Bitfield groups are ignored for destructor inheritance, which matches their representation but should remain deliberate.
- The dependency predicate must stay aligned with the type cases in `constrain`; adding new relevant `EdgeKind`s or `TypeKind`s requires updating both.

## Test/Build Signals

This file has no local tests. Behavioral signals come from C++ class/struct destructor integration tests and derive tests that verify `Copy` suppression. Running bindgen crate tests that include destructor inheritance, aliases, templates, and base classes is the relevant validation path.
