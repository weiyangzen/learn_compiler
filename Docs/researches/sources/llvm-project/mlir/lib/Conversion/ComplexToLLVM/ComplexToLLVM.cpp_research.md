# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToLLVM/ComplexToLLVM.cpp

## Purpose
Lowers selected Complex dialect operations to LLVM dialect operations and registers a generic Convert-to-LLVM dialect interface for Complex.

## Important APIs/data structures
`ComplexStructBuilder` manipulates the LLVM struct representation of complex numbers, with real at element 0 and imaginary at element 1. Conversion patterns handle `complex.abs`, `constant`, `create`, `re`, `im`, `add`, `sub`, `mul`, and `div`. `BinaryComplexOperands` packages unpacked lhs/rhs components. `ComplexToLLVMDialectInterface` plugs the patterns into `convert-to-llvm`.

## Control Flow
Patterns unpack complex operands from LLVM structs, perform floating-point LLVM operations, build a new LLVM struct, and replace the source op. Multiplication chooses FMA when the complex op has `contract` fast-math. Division delegates to shared algebraic or improved range-reduction helpers depending on `complexRange`. The pass creates an `LLVMTypeConverter`, marks Complex illegal in an `LLVMConversionTarget`, and applies partial conversion.

## Dependencies
Depends on Complex dialect, Arith fast-math flags and conversion to LLVM flags, LLVM dialect, LLVM common conversion patterns/type conversion, shared ComplexCommon division helpers, and ConvertToLLVM interfaces.

## Integration Points
Provides both a direct pass and `registerConvertComplexToLLVMInterface`, allowing the generic LLVM conversion pass to discover Complex lowering patterns from the dialect interface.

## Risks
Complex type layout must remain consistent with the LLVM type converter. Unsupported complex operations stay illegal only in the direct pass if no other patterns handle them. Fast-math conversion and FMA use can change numerical semantics.

## Test/build signals
Tests should inspect LLVM struct insert/extract operations, arithmetic op lowering, `contract` multiplication, division range modes, constant rewriting, direct pass behavior, and generic `convert-to-llvm` interface behavior.
