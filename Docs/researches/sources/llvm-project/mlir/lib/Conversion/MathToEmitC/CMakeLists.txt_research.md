# Research: sources/llvm-project/mlir/lib/Conversion/MathToEmitC/CMakeLists.txt

## Purpose
This file defines the `MLIRMathToEmitC` conversion library for lowering selected Math dialect operations to EmitC call-opaque operations and exposing the pass implementation.

## Important APIs/data structures
The build target is declared with `add_mlir_conversion_library` and includes `MathToEmitC.cpp` plus `MathToEmitCPass.cpp`. It exports the MathToEmitC conversion include directory and depends on `MLIRConversionPassIncGen`.

## Control flow
CMake creates one conversion library from the pattern and pass sources, wires in generated pass headers, links LLVM `Core`, and publishes its MLIR dependencies.

## Dependencies
The target links `MLIREmitCDialect`, `MLIRMathDialect`, `MLIRPass`, and `MLIRTransformUtils`. These cover emitted `emitc.call_opaque` ops, source Math ops, pass registration/base classes, and dialect conversion utilities.

## Integration points
Consumers can link this target to use `populateConvertMathToEmitCPatterns` or the generated Math-to-EmitC pass. Public link dependencies make the source and target dialects available to downstream tools.

## Risks
The CMake file must stay synchronized with the operation set in the pattern file and the pass file. If a new pass option or generated pass definition is added without preserving `MLIRConversionPassIncGen`, builds can fail at include-generation time.

## Test/build signals
A successful build compiles both the pattern and pass implementation and resolves EmitC, Math, Pass, and transform symbols. Conversion tests should link this library into an MLIR tool that can run the generated pass.
