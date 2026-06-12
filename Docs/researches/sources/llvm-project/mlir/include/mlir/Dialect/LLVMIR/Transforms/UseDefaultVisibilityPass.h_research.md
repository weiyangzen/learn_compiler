# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/Transforms/UseDefaultVisibilityPass.h

## Purpose
Declares the pass that updates default visibility for LLVM globals and function definitions.

## Important APIs/data structures
- Includes `mlir/Dialect/LLVMIR/LLVMDialect.h` for LLVM visibility-related declarations.
- Uses `GEN_PASS_DECL_LLVMUSEDEFAULTVISIBILITYPASS` with generated `Passes.h.inc`.
- Forward declares `mlir::Pass`.

## Control flow
This header only exposes generated pass construction declarations. Runtime behavior and the `visibility` option are defined by `Passes.td` and implementation code.

## Dependencies
Depends on LLVM dialect declarations and generated pass declarations.

## Integration points
Part of the LLVM transform pass include surface and aggregate `Passes.h`. It supports pipelines that emulate compiler-level default visibility policies over LLVM dialect IR.

## Risks
The pass affects linkage-visible ABI behavior. Applying hidden or protected visibility too broadly can make symbols unavailable to external linkers or dynamic loaders.

## Test/build signals
Build signal is successful inclusion of generated pass declarations. Tests should cover option parsing for hidden/protected visibility and verify only default-visibility globals/functions are updated.
