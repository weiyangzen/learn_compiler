# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestFormatUtils.h

## Purpose
This header declares the custom assembly-format parser/printer callbacks implemented in `TestFormatUtils.cpp`. Generated Test dialect operation parsers and printers call these declarations from custom directives in TableGen operation definitions.

## Important APIs/data structures
The declarations cover callbacks for operands, result types, captured type references, combined operands/types, regions, successors, attributes, attribute dictionaries, optional operands, switch cases, properties, optional custom parsing, type-elided attributes, dummy region refs, and dummy successor refs.

The exposed data types include `mlir::OpAsmParser::UnresolvedOperand`, `std::optional`, `SmallVectorImpl`, `Type`, `TypeRange`, `Value`, `OperandRange`, `Region`, `MutableArrayRef<Region>`, `Block`, `SuccessorRange`, `IntegerAttr`, `DictionaryAttr`, `DenseI64ArrayAttr`, `RegionRange`, `ArrayRef<int64_t>`, `TypeAttr`, and `Attribute`.

## Control flow
The header has no runtime control flow. Its function signatures are the contract between TableGen-generated operation code and handwritten parsing/printing logic. The grouping of declarations mirrors the implementation sections in `TestFormatUtils.cpp`.

## Dependencies
It includes `mlir/IR/OpImplementation.h`, which provides parser/printer, region, successor, attribute, and assembly support types. It also relies on standard types such as `std::optional` and `std::unique_ptr` through included MLIR/LLVM headers.

## Integration points
`TestOps.cpp` includes `TestFormatUtils.h` before generated op definitions. The generated `TestOps.cpp.inc` or sharded op sources can call these functions when an op's assembly format uses `custom<...>` directives. The functions are compiled into `MLIRTestDialect` through `TestFormatUtils.cpp`.

## Risks
Any signature drift between this header, the implementation, and TableGen custom directive references causes compile or link failures. The mixed return types (`ParseResult`, `OptionalParseResult`, and `bool`) are intentional and must match generated expectations. Removing declarations that look unused locally can break generated code.

## Test/build signals
Build signals are generated op sources compiling and linking against every callback. Runtime signals come from MLIR parser/printer roundtrip tests for custom-format ops and negative tests that rely on the declared parsers emitting failures or diagnostics.
