# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVTosaOps.h

## Purpose

This C++ header declares helper functionality for SPIR-V TOSA extension operation assembly. It is intentionally small and sits beside the TableGen TOSA op definitions.

## Important APIs/Data Structures

- Declares `mlir::spirv::parseSPIRV_I32_1DArmTensor(OpAsmParser &parser, DenseIntElementsAttr &attr)` returning `ParseResult`.
- Declares `mlir::spirv::printSPIRV_I32_1DArmTensor(OpAsmPrinter &printer, Operation *, DenseIntElementsAttr attr)`.
- Includes builtin attribute/type headers so the helper signatures can use `DenseIntElementsAttr`.
- Places the helper in namespace `mlir::spirv`.

## Control Flow

No algorithmic control flow is present in the header. It only declares parser/printer helpers implemented elsewhere.

## Dependencies

- Includes `mlir/IR/BuiltinAttributes.h`, `mlir/IR/BuiltinTypes.h`, and `mlir/IR/OpImplementation.h` for dense integer attributes, operation assembly parser/printer classes, and `ParseResult`.
- The helper is expected to support custom assembly parsing used by SPIR-V Arm/TOSA tensor syntax in the corresponding TableGen files.

## Integration Points

`SPIRVOps.h` includes this header before generated op declarations. `SPIRVTosaOps.td` uses custom assembly directives such as `custom<SPIRV_I32_1DArmTensor>`, and this header provides parser/printer support that generated or hand-written assembly code can call.

## Risks

- The header exposes only the declaration, so implementation drift can break generated parser code at link time.
- Parser and printer behavior must remain synchronized with tensor attribute/type constraints in `SPIRVTosaTypes.td` and assembly formats in `SPIRVTosaOps.td`.
- Because it is included by the main `SPIRVOps.h`, extra dependencies here would affect every SPIR-V operation user.

## Test/Build Signals

Build signals include successful compilation and linking of generated SPIR-V operation parsers. Parser/printer tests for TOSA ops with Arm tensor shape attributes are the key behavioral tests.
