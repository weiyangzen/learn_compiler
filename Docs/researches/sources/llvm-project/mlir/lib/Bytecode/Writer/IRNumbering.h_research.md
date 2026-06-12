# Research: sources/llvm-project/mlir/lib/Bytecode/Writer/IRNumbering.h

## Purpose
This header declares the numbering model used before bytecode emission. It assigns compact integer IDs to dialects, attributes, types, operation names, operations, blocks, values, regions, and dialect resources so the writer can emit references instead of duplicating full IR objects.

## Important APIs/data structures
Core data structures are `AttrTypeNumbering`, `AttributeNumbering`, `TypeNumbering`, `OpNameNumbering`, `DialectResourceNumbering`, `DialectNumbering`, `OperationNumbering`, and `IRNumberingState`. `IRNumberingState` exposes range accessors for numbered dialects/attrs/types/op names, `getNumber` overloads for each IR unit, `getBlockValueCount`, `getOperationCount`, `isIsolatedFromAbove`, and `getDesiredBytecodeVersion`.

## Control Flow
The header describes the state contract rather than implementing it. Construction of `IRNumberingState` performs the complete numbering pass, after which the bytecode writer queries stable IDs. Private helpers split numbering by entity kind and include a fake `NumberingDialectWriter` for discovering nested entities through dialect bytecode callbacks.

## Dependencies
It depends on MLIR operation implementation types, `Attribute`, `Type`, `OperationName`, `Value`, `Block`, `Region`, `AsmDialectResourceHandle`, and LLVM `MapVector`, `SetVector`, and `StringMap`. It forward-declares `BytecodeDialectInterface` and `BytecodeWriterConfig` to keep the header focused.

## Integration Points
This header is included by `IRNumbering.cpp` and `BytecodeWriter.cpp`. The writer uses it as the authoritative source for all cross-section IDs and for region isolation information needed by lazy IR section emission.

## Risks
The correctness risk is stale or incomplete numbering: every object later referenced by the bytecode writer must have been discovered. The APIs assert on missing numbers, so gaps usually fail loudly in debug builds but can still indicate a missed traversal or version-specific path.

## Test/build signals
Build signal is successful compilation of `MLIRBytecodeWriter`. Test signals are bytecode round-trips for nested regions, resources, opaque attrs/types, custom dialect encodings, repeated references, and cross-region uses that affect isolation state.

