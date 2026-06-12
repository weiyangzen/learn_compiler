# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMDialect.h

## Purpose
This C++ header declares the MLIR NVVM dialect public interface. It connects NVVM operations and attributes to the LLVM dialect, GPU dialect concepts, PTX builder support, memory-space interfaces, LLVM IR module translation, and NVPTX intrinsic IDs.

## Important APIs/Data Structures
The header includes generated enum declarations from `NVVMOpsEnums.h.inc`, generated attribute classes from `NVVMOpsAttributes.h.inc`, generated op classes from `NVVMOps.h.inc`, and the generated dialect class from `NVVMOpsDialect.h.inc`.

It defines comparison operators between `unsigned` values and `NVVMMemorySpace`, `kSharedMemoryAlignmentBit` with value 128, and `IDArgPair`, a pair of `llvm::Intrinsic::ID` and `llvm::SmallVector<llvm::Value *>`. It declares `inferMMAType`, which maps NVVM MMA type/fragment/shape characteristics to an MLIR element type and register count.

## Control Flow
The header itself has no executable control flow beyond inline memory-space comparison operators. Its included generated classes provide runtime behavior for NVVM ops, attributes, and dialect registration. `inferMMAType` is declared for later use by MMA-related op verification or lowering logic.

## Dependencies
The file depends on bytecode operation interfaces, the GPU dialect, `BasicPtxBuilderInterface`, `LLVMDialect`, `NVVMRequiresSMTraits`, pointer memory-space interfaces, core IR dialect/op definition headers, integer range inference, side effects, LLVM IR module translation, and LLVM's `IntrinsicsNVPTX.h`. These dependencies show that NVVM ops are both MLIR operations and lowering hooks for NVPTX intrinsics/PTX emission.

## Integration Points
The generated op and attribute classes are the main C++ API used by passes and translations that manipulate NVVM IR. Memory-space operators make address-space comparisons easier when bridging numeric LLVM address spaces and `NVVMMemorySpace` enum values. `IDArgPair` supports APIs that return a target intrinsic ID plus translated LLVM operands. `inferMMAType` ties NVVM matrix operations to the register layout encoded by NVPTX intrinsic definitions.

## Risks
The header is sensitive to generated include availability and include order. Changes in `NVVMMemorySpace` enum values can break numeric address-space comparisons. `kSharedMemoryAlignmentBit` encodes a target ABI assumption. `inferMMAType` must stay synchronized with NVPTX intrinsic register layout expectations; otherwise MMA op lowering or verification can infer incorrect result types or register counts.

## Test/Build Signals
C++ build failures will expose stale generated headers, missing dependencies, or namespace mismatches. Dialect registration tests should ensure generated NVVM ops and attributes are visible. Translation tests should check NVPTX intrinsic mapping and address-space handling. MMA verifier/lowering tests should cover `inferMMAType` combinations across MMA type, fragment, rows, and columns.
