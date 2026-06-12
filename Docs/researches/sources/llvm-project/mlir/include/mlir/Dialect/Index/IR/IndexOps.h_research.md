# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/IndexOps.h

## Purpose

`IndexOps.h` is the public C++ declaration header for Index dialect operations. It gathers the required MLIR interfaces, Index attributes, and generated op class declarations.

## Important APIs and Data Structures

- Includes `BytecodeOpInterface`, `CastInterfaces`, `InferIntRangeInterface`, `InferTypeOpInterface`, and `SideEffectInterfaces`.
- Includes `IndexAttrs.h` so op classes can reference `IndexCmpPredicateAttr`.
- Forward-declares `PatternRewriter`, `IndexCmpPredicate`, and `IndexCmpPredicateAttr`.
- Defines `GET_OP_CLASSES` before including `IndexOps.h.inc`.

## Control Flow

C++ clients include this header to construct, match, parse, print, fold, or rewrite Index dialect operations. Generated classes expand from `IndexOps.h.inc` and expose methods defined by traits and interfaces in `IndexOps.td`.

## Dependencies

The header depends on generated operation declarations from the Index dialect TableGen target. It also depends on builtin types and operation implementation headers required by generated method signatures.

## Integration Points

Passes, folders, canonicalizers, and conversions that manipulate Index operations include this header. It is the bridge between ODS definitions in `IndexOps.td` and C++ implementation files that provide custom folders, canonicalizers, and builders.

## Risks

Generated method signatures depend on the included interface headers. Removing an include can break downstream compilation only when a generated op uses that interface. Forward declarations must remain compatible with generated enum and attribute declarations.

## Test and Build Signals

Build signals include successful inclusion by Index dialect implementation and transforms. Runtime/test signals include constructing all generated ops, invoking folders/canonicalizers, using cast interfaces for `index.casts` and `index.castu`, and querying integer range inference.
