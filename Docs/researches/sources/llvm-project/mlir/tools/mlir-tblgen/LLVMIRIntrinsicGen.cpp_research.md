# Research: sources/llvm-project/mlir/tools/mlir-tblgen/LLVMIRIntrinsicGen.cpp

## Purpose
`LLVMIRIntrinsicGen.cpp` converts LLVM TableGen `Intrinsic` records into MLIR ODS operation definitions for LLVM dialect intrinsic operations.

## Important APIs/Data Structures
The generator registers `gen-llvmir-intrinsics`. Command-line options include `-llvmir-intrinsics-filter`, `-dialect-opclass-base`, `-llvmir-intrinsics-access-group-regexp`, and `-llvmir-intrinsics-alias-analysis-regexp`. `LLVMIntrinsic` wraps an LLVM `Intrinsic` record and exposes operation name, proper record name, operand/result counts, side-effect and commutativity traits, and overloadable operand/result indices.

## Control Flow
`emitIntrinsics` emits a source header and required includes, walks all `Intrinsic` records, filters by substring when requested, and emits each matching intrinsic. `emitIntrinsic` computes metadata requirements using regexes, collects traits from intrinsic properties, builds the operand list, computes overloadable result/operand index lists, and emits a `def LLVM_<name> : <base><...>, Arguments<(ins ...)>;` ODS definition.

## Dependencies
The file depends on `mlir/TableGen/GenInfo.h`, LLVM `MachineValueType`, generated `GenVT.inc`, command-line support, regex, pretty stack trace/signal headers, and TableGen records/backend/errors.

## Integration Points
The generated ODS includes `mlir/Dialect/LLVMIR/LLVMOpBase.td` and `mlir/Interfaces/SideEffectInterfaces.td`, and feeds later MLIR TableGen generators that produce operation classes and LLVM conversion code. The emitted base class defaults to `LLVM_IntrOp` but can be overridden.

## Risks
Operation naming assumes LLVM intrinsic records start with `int_` and target-specific records align with `TargetPrefix`. Overload detection depends on LLVM `MVT` names such as `iAny`, `fAny`, `Any`, `pAny`, and `vAny`. Metadata regex options can silently change generated operands for broad sets of intrinsics.

## Test/Build Signals
Build coverage is from `mlir-tblgen` and the `CodeGenTypes` link component in CMake. Functional signals are `-gen-llvmir-intrinsics` tests with filters, overloadable types, commutative/no-memory traits, metadata regexes, and generated ODS that subsequently compiles through op generation.
