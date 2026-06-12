# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/IR/XeGPU.h

## Purpose
This is the public C++ include header for XeGPU IR. It includes required MLIR dependencies, forward declares key XeGPU classes, defines a layout hierarchy enum, and includes generated dialect, enum, interface, attribute, type, and operation declarations.

## Important APIs/Data Structures
Forward declarations include `TensorDescType`, `DistributeLayoutAttr`, `LayoutAttr`, and `SliceAttr`. `LayoutKind` distinguishes `Lane`, `InstData`, and `Subgroup` levels for layout comparison/propagation. Generated includes provide enum classes, attribute interfaces, dialect declarations, op interfaces, attr definitions, type definitions, and op classes.

## Control Flow
There is no runtime control flow. Compile-time behavior is organized by include order: base declarations, generated enum/interface/dialect includes, then generated attr/type/op classes.

## Dependencies
The header depends on bytecode op interface, Arith, indexing utilities, Vector IR, built-in types, dialect/type/value support, shaped op interfaces, side effects, and view-like interfaces.

## Integration Points
XeGPU passes and conversions include this header to build or inspect XeGPU IR. The generated interfaces and attrs are used by layout-aware operations and transformations.

## Risks
Generated include ordering must remain compatible with forward declarations and type references. `LayoutKind` is a public C++ enum used by layout compatibility APIs; changes affect downstream code.

## Test/Build Signals
Build should compile this header after all XeGPU TableGen targets. Include tests should reference `xegpu::LayoutKind`, generated attrs, types, and ops.
