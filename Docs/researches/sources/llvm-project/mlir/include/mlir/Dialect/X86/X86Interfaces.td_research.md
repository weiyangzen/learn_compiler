# Research: sources/llvm-project/mlir/include/mlir/Dialect/X86/X86Interfaces.td

## Purpose
This TableGen file defines the X86 dialect's intrinsic operation interface.

## Important APIs/Data Structures
`X86IntrinsicOpInterface` is an op interface named `X86IntrinsicOp` that extends `OneToOneIntrinsicOpInterface`. Its description identifies it as a wrapper interface for operations representing X86 LLVM intrinsics.

## Control Flow
There is no runtime control flow in this file. TableGen emits interface declarations and definitions used by generated X86 ops.

## Dependencies
It includes generic MLIR interfaces and LLVM dialect interfaces TableGen files. It sets `cppNamespace = "::mlir::x86"`.

## Integration Points
`X86.td` attaches this interface to intrinsic-like AVX, AVX512, AVX10, and AMX operations. LLVM export code can use the common interface to lower X86 ops to LLVM intrinsic calls.

## Risks
Because this interface inherits one-to-one intrinsic behavior, operations using it must provide correct intrinsic names and operands. Misusing it for ops that do not lower one-to-one can create incorrect conversion assumptions.

## Test/Build Signals
TableGen should generate `X86Interfaces.h.inc` and `.cpp.inc`. Tests should verify interface methods are available on X86 intrinsic-like ops and are consumed by LLVM export patterns.
