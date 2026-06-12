# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-operand.td

## Purpose
This file tests generated operation operand declarations and builder definitions for normal, variadic, and mixed operand lists.

## Important APIs/Data Structures
It defines `Test_Dialect`, a reusable `NS_Op` class, and operations `OpA`, `OpB`, and `OpD`. The operand configurations are a single `I32` operand, a single `Variadic<I32>` operand, and a mix of variadic tensor operands with a normal tensor operand under `SameVariadicOperandSize`.

## Control Flow
The generator emits declarations with `odsIndex_*` constants, typed accessors, and builders. FileCheck verifies that fixed operands add assertions for exact count, variadic operands avoid fixed-size assertions, and mixed operands are appended in declaration order. For `OpD`, accessors use `getODSOperands` and cast the fixed tensor operand to `TypedValue<TensorType>`.

## Dependencies
The file includes `mlir/IR/OpBase.td` and uses standard operand constraints such as `I32`, `AnyTensor`, `Variadic`, and the `SameVariadicOperandSize` trait.

## Integration Points
The test guards the generated C++ API consumed by dialect authors and downstream code when constructing or accessing operands. It also ties into the variadic operand segment logic used by operation definitions.

## Risks
The test is small but precise; changes in builder overload policy or accessor return types can break it. Its coverage is limited to three representative operand shapes, not every optional/segment-size combination.

## Test/Build Signals
The run lines invoke `mlir-tblgen -gen-op-defs` and `-gen-op-decls`. Passing means generated builder and accessor code for these operand configurations matches the expected C++ contract.
