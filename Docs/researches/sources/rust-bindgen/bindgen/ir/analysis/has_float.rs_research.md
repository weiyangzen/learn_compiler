# Research: sources/rust-bindgen/bindgen/ir/analysis/has_float.rs

## Purpose

This file implements a fix-point analysis that marks IR items containing floating-point data, either directly or through aliases, arrays, vectors, compounds, bitfields, bases, or template instantiations. Bindgen can use this to make trait and codegen decisions where floats differ from integers, such as hashing behavior.

## Important APIs/Data Structures

- `HasFloat<'ctx>` implements `MonotoneFramework<Node = ItemId, Output = HashSet<ItemId>>`.
- `has_float` stores items known to contain floats.
- `dependencies` is a reversed dependency graph generated from edges that can propagate float containment.
- `consider_edge` includes base, field, type-reference, variable-type, template-argument, template-declaration, and template-parameter-definition edges.

## Control Flow

The analysis starts from allowlisted items. `constrain` returns immediately for items already marked and ignores non-type items. Primitive `Float` and `Complex` types insert themselves. Arrays and vectors propagate from their element type. Aliases, template aliases, resolved references, and block pointers propagate from the referred type. Compound types inspect base members and all fields, including bitfield units. Template instantiations inspect both arguments and definition.

Changed nodes enqueue dependents through the reversed dependency map.

## Dependencies

The file depends on `BindgenContext`, `ItemId`, `TypeKind`, `Field`, `FieldMethods`, traversal `EdgeKind`, and the shared monotone framework. It assumes field and bitfield type IDs in `CompInfo` have already been resolved.

## Integration Points

The result is stored by the broader IR context for consumers that need to know whether a type contains floats. It works with `comp.rs` field/bitfield representation and with template/alias type modeling from the IR.

## Risks

- Trace messages contain wording mistakes, but behavior is set membership based and unaffected.
- Opaque types are treated as not having floats; if an opaque layout hides float fields, downstream logic will not see them through this analysis.
- Dependency selection must remain synchronized with the propagation cases; missing a new edge kind would prevent reprocessing when a nested type becomes float-containing.

## Test/Build Signals

There are no local unit tests. Integration coverage should include structs with float fields, arrays/vectors of floats, bitfields, aliases, template arguments, and block pointers. Bindgen test suites that inspect generated trait implementations for float-containing types are the best signal.
