# Research: sources/llvm-project/mlir/include/mlir/Interfaces/DestinationStyleOpInterface.td

## Purpose
This TableGen file defines the destination-passing style operation interface. DPS operations designate a consecutive mutable range of "init" operands that act as destination tensors or buffers and distinguish them from ordinary input operands.

## Important APIs/Data Structures
The required method is `getDpsInitsMutable() -> MutableOperandRange`. Shared generated helpers include `getDpsInits`, `getNumDpsInits`, `getDpsInitOperand`, `setDpsInitOperand`, `getDpsInputOperands`, `getDpsInputs`, `getDpsInputOperand`, `isDpsInput`, `isDpsInit`, `isScalar`, `getTiedOpResult`, `getTiedOpOperand`, `hasPureBufferSemantics`, and `hasPureTensorSemantics`.

## Control Flow
The implementation supplies the init operand range. Generated helpers derive input operands by excluding that range, map tensor init operands to corresponding operation results by position, and classify the operation as tensor-style or buffer-style by scanning operand types. Verification delegates to `detail::verifyDestinationStyleOpInterface`.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references MLIR values, operands, `BaseMemRefType`, `TensorType`, `MutableOperandRange`, `OperandRange`, and LLVM range helpers.

## Integration Points
This interface is consumed by tiling, bufferization, tensor slice insertion/extraction, and structured transformation passes. It provides the common contract for ops whose results are tied to destination operands.

## Risks
The contract assumes init operands form a consecutive range and tensor inits tie one-to-one with results. Violating that ordering breaks `getTiedOpResult` and `getTiedOpOperand`. Mixed tensor/memref operands can cause neither pure tensor nor pure buffer semantics to hold, so transformations must check the helpers before applying specialized rewrites.

## Test/Build Signals
Tests should verify invalid init ranges, mismatched tensor init/result counts, type mismatches, no-result requirements for pure buffer semantics, and correct input/init partitioning when inits appear in the middle of the operand list. Build success depends on generated interface code and the verifier implementation.
