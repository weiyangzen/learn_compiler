# Research: sources/llvm-project/mlir/include/mlir/IR/AttrTypeSubElements.h

## Purpose

`AttrTypeSubElements.h` provides generic utilities for walking and replacing attributes and types nested inside other attributes, types, and parameter containers. It supports both simple acyclic replacement and custom cycle-aware replacement.

## Important APIs/Data Structures

- `AttrTypeWalker` registers attribute/type walk callbacks and recursively walks sub-elements in pre- or postorder.
- `AttrTypeReplacerBase<Concrete>` implements replacement registration and shared operation-wide replacement routines.
- `AttrTypeReplacer` adds simple caching for non-cyclic replacement.
- `CyclicAttrTypeReplacer` adds `CyclicReplacerCache` and user-provided cycle breakers.
- `AttrTypeImmediateSubElementWalker` is passed to handlers to visit immediate attributes and types.
- `AttrTypeSubElementReplacements`, `AttrSubElementReplacements`, and `TypeSubElementReplacements` stream replacement arrays into handlers.
- `AttrTypeSubElementHandler<T>` has specializations for attributes/types, `ArrayRef<T>`, and tuples containing sub-elements.
- Detail helpers implement generated-interface walk and replace logic through storage keys and available `get` constructors.

## Control Flow

Walkers invoke the most recently registered callbacks first, recursively entering immediate sub-elements exposed by attribute/type interfaces. Replacement similarly asks registered replacement functions from newest to oldest; a successful replacement may continue into sub-elements or skip recursion using `WalkResult`.

Generated attribute/type sub-element interfaces call `walkImmediateSubElementsImpl` to derive immediate children from storage keys. Replacement rebuilds a new key with replaced child attributes/types and reconstructs the derived attribute/type using the most suitable `get` method.

## Dependencies

The file depends on `MLIRContext`, `Visitors`, `CyclicReplacerCache`, LLVM `ArrayRef`/`DenseMap`, C++ optional/tuple utilities, and forward-declared `Attribute` and `Type` classes.

## Integration Points

This machinery underpins recursive attribute/type rewriting, operation attribute/location/type replacement, generated `SubElementInterface` implementations, and named attribute sub-element handling. It is used by `Attribute::walk` and `Attribute::replace` helpers declared in `Attributes.h`.

## Risks

The simple replacer skips in-progress repeated elements, so cyclic replacement logic must use `CyclicAttrTypeReplacer` with valid cycle breakers. Handler replacement order must match the walk order exactly. ArrayRef replacement may return references to replacement storage, so callers must respect lifetimes controlled by the surrounding rebuild path.

## Test/Build Signals

Signals include recursive walk order tests, replacement tests over attributes, types, arrays, tuples, named attributes, operation attributes/locations/types, and explicit cyclic replacement tests that verify cycle breakers terminate and produce valid replacements.
