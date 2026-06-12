# Research: sources/llvm-project/mlir/lib/Dialect/Index/IR/IndexDialect.cpp

## Purpose
Initializes the Index dialect and declares dialect-wide interfaces.

## Important APIs/data structures
Defines `IndexInlinerInterface`, which allows all Index dialect ops to be inlined, and `IndexDialect::initialize`, which registers attributes, operations, the inliner interface, and a promised `ConvertToLLVMPatternInterface`.

## Control Flow
When the dialect is loaded, initialization registers attributes and operations first, then adds the inliner interface and declares that a ConvertToLLVM pattern interface will be provided elsewhere.

## Dependencies
Depends on Index dialect headers, ConvertToLLVM interface declarations, and inlining utilities.

## Integration Points
The inliner interface permits Index ops to move through inlining transformations. The promised LLVM conversion interface connects the dialect to lowering infrastructure without implementing it in this file.

## Risks
Declaring a promised interface requires a matching implementation in conversion code; otherwise clients requesting it can fail. Marking all ops legal to inline assumes Index ops remain side-effect-free and region-independent.

## Test/build signals
Tests should cover dialect loading, inliner behavior with Index ops, and availability of the promised conversion interface in full conversion builds.
