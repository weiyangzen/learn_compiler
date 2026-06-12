# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMInterfaces.h

## Purpose

`LLVMInterfaces.h` is the public C++ header for LLVM dialect operation, type, and attribute interfaces. It declares verifier helper functions and includes generated interface declarations.

## Important APIs and Data Structures

- `LLVM::detail::verifyAccessGroupOpInterface` validates access group metadata on implementing memory ops.
- `LLVM::detail::verifyAliasAnalysisOpInterface` validates alias analysis metadata.
- `LLVM::detail::verifyDereferenceableOpInterface` validates dereferenceable metadata and pointer-result shape.
- Includes generated `LLVMInterfaces.h.inc`.
- Forward-declares `LLVMTypeConverter` and `RewriterBase` used by generated interface signatures.

## Control Flow

Generated interfaces call the detail verifier functions from their `verify` hooks. Operations implementing the interfaces then get uniform getters/setters and validation behavior for metadata, flags, target information, intrinsic lowering, and pointer element type sizing.

## Dependencies

The header includes `LLVMAttrs.h` because interface methods use LLVM attribute classes. It depends on TableGen output from `LLVMInterfaces.td`.

## Integration Points

LLVM dialect operation definitions include generated interfaces for fastmath, overflow flags, exact/disjoint/non-negative flags, access groups, alias analysis, dereferenceable metadata, FP behavior, rounding mode, and intrinsic conversion. Type and attribute definitions also use generated interfaces.

## Risks

Verifier helpers must match the default attribute names expected by generated interface methods. If an operation implements an interface but uses different attribute storage, it must override methods or verification will inspect the wrong fields.

## Test and Build Signals

Build signals include successful generation and inclusion of `LLVMInterfaces.h.inc`. Test signals include verifier failures for malformed metadata arrays, dereferenceable misuse on non-pointer results, and interface getter/setter behavior on representative memory and arithmetic operations.
