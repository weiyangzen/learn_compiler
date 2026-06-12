# Research: sources/llvm-project/mlir/include/mlir/Dialect/Complex/IR/ComplexBase.td

## Purpose
Defines the Complex dialect base metadata and shared enum attributes.

## Important APIs/Data Structures
Important definitions are `Complex_Dialect`, `Complex_CRF_improved`, `Complex_CRF_basic`, `Complex_CRF_none`, and `Complex_ComplexRangeFlags`. The dialect is named `complex`, uses C++ namespace `::mlir::complex`, depends on Arith, has a constant materializer, and uses default attribute parsing/printing.

## Control Flow
TableGen consumes this base file from op and attribute specs to attach definitions to the same dialect and emit enum support.

## Dependencies
Includes `EnumAttr.td` and `OpBase.td`.

## Integration Points
Integrated by `ComplexOps.td`, `ComplexAttributes.td`, and generated includes referenced by `Complex.h`.

## Risks
Changing dialect name, namespace, or enum bit assignments is an IR compatibility change. Dependent dialect declarations must match implementation registration.

## Test/Build Signals
Build signals are generated dialect and enum declarations. Parser/printer tests for complex ops and range flags validate the TableGen metadata.
