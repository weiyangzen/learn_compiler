# Research: sources/llvm-project/mlir/include/mlir/TableGen/Operator.h

## Purpose
This header declares the main TableGen wrapper around MLIR operation definitions.

## Important APIs/Data Structures
`InferredResultType` records result type inference from an argument or another result with an optional transformer. `Operator` exposes dialect and operation names, C++ class/adaptor names, operands, attributes, properties, arguments, results, traits, regions, successors, builders, documentation, assembly format, extra code, inferred result types, accessor names, folder and property encoding flags. `OperandAttrOrProp` packs an argument kind and index.

## Control Flow
The constructor parses an op record, populates operands, attributes, properties, results, successors, regions, traits, builders, argument mappings, and type inference information. Generators query these ranges and helpers to emit op classes, adaptors, builders, verifiers, parsers, printers, folders, and documentation.

## Dependencies
It depends on `LLVM.h`, TableGen wrappers for arguments, attributes, builders, dialects, properties, regions, successors, traits, and types, plus LLVM pointer unions, vectors, string maps, and source locations.

## Integration Points
This is central to ODS operation emission and interacts with nearly every TableGen support wrapper in this group.

## Risks
Raw pointers in `Argument` ranges point into internal vectors. Invariants such as unique names, variadic ordering, and result type inference must be checked before generation. Exposing the underlying record is useful but couples emitters to TableGen internals.

## Test/Build Signals
Tests should cover ops with mixed operands, attributes, properties, variadic entities, regions, successors, traits, custom builders, inferred result types, custom assembly formats, folders, and custom property encoding.
