# Research: sources/llvm-project/mlir/lib/Dialect/DLTI/TransformOps/DLTITransformOps.cpp

## Purpose
This file implements DLTI Transform dialect operations, primarily the operation that queries DLTI attributes from payload operations.

## Important APIs/data structures
`transform::QueryOp` implements `getEffects` and `applyToOne`. `DLTITransformDialectExtension` registers generated DLTI transform ops. The implementation consumes `DLTIQueryInterface`, `DataLayoutEntryKey`, and transform dialect utilities such as `ApplyToEachResultList`, `TransformState`, and `TransformRewriter`.

## Control flow
`QueryOp::getEffects` declares that it reads the target handle, reads payload IR, and produces result handles. `applyToOne` converts each key attribute into a `DataLayoutEntryKey`, accepting only `StringAttr` and `TypeAttr`. It then calls `dlti::query` on the target operation with diagnostic emission enabled. Query failure becomes a silenceable transform failure; success appends the resulting attribute to the transform result list.

## Dependencies
The file depends on DLTI dialect/query APIs, Transform interfaces, Transform utils, and DataLayout interfaces. Generated op declarations/classes are included from `DLTITransformOps.cpp.inc`.

## Integration points
`mlir::dlti::registerTransformDialectExtension` adds `DLTITransformDialectExtension` to a `DialectRegistry`. Transform scripts can then use the generated DLTI query op to produce handles/parameters from target layout information.

## Risks
Only string and type keys are accepted; other attribute forms produce definite failure. Because `dlti::query` walks ancestor attributes, transform behavior depends on payload attribute placement. Query failures are silenceable, so callers must decide whether to suppress or propagate them.

## Test/build signals
The CMake target links this file into `MLIRDLTITransformOps`. Tests should cover string-key and type-key queries, wrong key attribute types, missing queryable attributes, missing nested keys, and transform side-effect modeling.
