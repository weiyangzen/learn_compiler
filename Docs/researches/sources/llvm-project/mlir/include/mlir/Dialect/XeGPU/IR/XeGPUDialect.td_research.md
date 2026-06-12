# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/IR/XeGPUDialect.td

## Purpose
This TableGen file defines the XeGPU dialect record, including its name, namespace, summary, description, dependent dialects, default parser/printer behavior, and extra C++ helper declarations.

## Important APIs/Data Structures
`XeGPU_Dialect` has `name = "xegpu"` and `cppNamespace = "::mlir::xegpu"`. It depends on `arith::ArithDialect`, uses default type and attribute parsers/printers, and declares two helpers: `isSharedMemory(const MemRefType &)` and a templated `slice` helper that drops selected dimensions from an array.

## Control Flow
There is no runtime flow in TableGen. The generated dialect class will expose the declared helpers; `slice` iterates over an array and omits indices contained in the `dims` list.

## Dependencies
The file includes `mlir/IR/OpBase.td`. The extra declarations refer to `MemRefType`, `llvm::SmallVector`, `llvm::ArrayRef`, `llvm::enumerate`, and `llvm::is_contained` in generated C++ context.

## Integration Points
`XeGPUAttrs.td` includes this file and uses `XeGPUDialect::slice` in `SliceAttr` effective layout methods. `XeGPU.h` includes generated dialect declarations produced from this record.

## Risks
`isSharedMemory` accepts several memory-space encodings according to the comment; implementation must stay aligned with GPU and target address-space conventions. The templated `slice` helper removes dimensions by index and assumes `dims` refers to valid positions.

## Test/Build Signals
Build should generate `XeGPUDialect.h.inc`. Tests should cover dialect loading, default attribute/type parsing, `isSharedMemory` behavior for documented memory spaces, and `slice` behavior used by layout attributes.
