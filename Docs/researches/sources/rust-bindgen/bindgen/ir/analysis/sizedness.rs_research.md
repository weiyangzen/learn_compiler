# Research: sources/rust-bindgen/bindgen/ir/analysis/sizedness.rs

## Purpose

This file computes whether each IR type is zero-sized, non-zero-sized, or dependent on template type parameters. Bindgen uses this to preserve C++ object-address rules, decide base-class storage, and model layouts for empty or generic compounds.

## Important APIs/Data Structures

- `SizednessResult` is a chain lattice: `ZeroSized`, `DependsOnTypeParam`, `NonZeroSized`.
- `SizednessAnalysis<'ctx>` implements `MonotoneFramework<Node = TypeId, Output = HashMap<TypeId, SizednessResult>>`.
- `sized` stores only non-`ZeroSized` results; missing entries mean zero-sized.
- `Sizedness` is a lookup trait with `sizedness` and convenience `is_zero_sized`.

## Control Flow

`new` builds dependencies with `generate_dependencies`, then filters item IDs to type IDs. The worklist starts with allowlisted type IDs. `constrain` exits when a type is already known `NonZeroSized`, then checks whether the type has its own vtable pointer and whether it is opaque with known layout.

Type cases assign lattice values directly for known primitives, references, pointers, Objective-C objects, arrays, vectors, void, and type parameters. Aliases, block pointers, and resolved type references forward from the inner type. Template instantiations forward from their definition. Compound types are non-zero if they have fields; otherwise they join base-member results.

## Dependencies

The analysis depends on `BindgenContext`, `TypeId`, `TypeKind`, `IsOpaque`, traversal `EdgeKind`, `HasVtable`, and the shared monotone framework. It uses `HashMap` and standard comparison/bit-or helpers for lattice joins.

## Integration Points

`Base::requires_storage` in `comp.rs` uses `is_zero_sized` to skip storing zero-sized bases that would otherwise alter generated Rust layout. Codegen can use `Sizedness` lookup to decide whether to add dummy address bytes for C++ empty types. The analysis consumes vtable results before deciding sizedness for polymorphic classes.

## Risks

- Empty compounds with base classes rely on prior base sizedness results; edge predicates must preserve those dependencies.
- Opaque types are sized only by available layout; missing layout defaults to zero-sized, which is conservative for some generated representations but can hide actual size.
- Template instantiations only forward from the template definition, and the comment notes incomplete handling for type-parameter-dependent sizedness.

## Test/Build Signals

There are no in-file tests. Relevant validation is generated layout tests for empty structs/classes, base classes, virtual methods, opaque types with layouts, arrays, vectors, and class templates whose size depends on template parameters.
