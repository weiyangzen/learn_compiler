# Research: sources/rust-bindgen/bindgen/ir/analysis/has_type_param_in_array.rs

## Purpose

This file marks IR items that contain an array whose element type is a template type parameter. This condition matters because arrays of generic parameters can force opaque generation or conservative handling in Rust bindings.

## Important APIs/Data Structures

- `HasTypeParameterInArray<'ctx>` implements `MonotoneFramework<Node = ItemId, Output = HashSet<ItemId>>`.
- `has_type_parameter_in_array` stores all positive items.
- `dependencies` is a reversed graph over edges that can propagate this property.
- `consider_edge` includes fields, bases, type references, var types, and template-related edges.

## Control Flow

The initial worklist is the allowlisted item set. `constrain` skips already-positive items and non-types. Most scalar, pointer, reference, vector, enum, Objective-C, opaque, and unresolved types are negative. For `TypeKind::Array`, the element type is resolved to its canonical type and the current item is marked only if the element is `TypeParam`. Aliases and block pointers propagate from their target. Compound types propagate from base members and data fields, but ignore bitfield units. Template instantiations propagate from arguments or the template definition.

## Dependencies

The analysis uses `BindgenContext`, `ItemId`, `TypeKind`, `Field`, `FieldMethods`, traversal `EdgeKind`, and the shared monotone framework. It depends on canonical type resolution to look through aliases when checking array element type.

## Integration Points

The output is consumed by context/codegen paths that need to know whether a generated type's layout includes arrays parameterized by template type parameters. It integrates with compound field modeling, alias resolution, and template instantiation modeling.

## Risks

- Only direct arrays whose canonical element type is `TypeParam` are marked at the array case; nested arrays or arrays of compounds rely on propagation through the referenced element's own analysis result.
- Bitfield units are ignored, which is consistent with the property name but should be revisited if template-parameter bitfields become relevant.
- Opaque types are negative, so information hidden by opaqueness is intentionally not discovered.

## Test/Build Signals

No unit tests live in this file. Relevant coverage comes from bindgen template tests involving arrays of template parameters, aliases to such arrays, structs containing them, and template instantiations that propagate the property.
