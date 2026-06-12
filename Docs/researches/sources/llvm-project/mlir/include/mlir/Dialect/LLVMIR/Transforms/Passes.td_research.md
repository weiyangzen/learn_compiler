# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/Transforms/Passes.td

## Purpose
Defines LLVM dialect transform passes for TableGen-generated C++ declarations, registration, C API wrappers, and documentation.

## Important APIs/data structures
- `LLVMAddComdats`: module pass adding COMDATs to `linkonce` and `linkonce_odr` functions.
- `LLVMLegalizeForExportPass`: legalizes LLVM dialect operations for LLVM IR translation and depends on `LLVM::LLVMDialect`.
- `LLVMRequestCWrappersPass`: `func::FuncOp` pass adding attributes to request C wrapper emission.
- `LLVMUseDefaultVisibilityPass`: module pass replacing default global/function visibility with a configured LLVM visibility option.
- `NVVMOptimizeForTargetPass`: pass named `llvm-optimize-for-nvvm-target`.
- `DIScopeForLLVMFuncOpPass`: module pass materializing debug-info subprogram attributes on LLVM functions, with `emission-kind` option.

## Control flow
Pass definitions are declarative. CMake runs pass TableGen backends over this file; generated code exposes pass constructors, registration hooks, C API fragments, and documentation. Runtime control flow is owned by the pass implementations referenced by the generated declarations.

## Dependencies
Includes `mlir/Dialect/LLVMIR/LLVMOps.td` and `mlir/Pass/PassBase.td`. Option types refer to LLVM dialect enums such as `LLVM::Visibility` and `LLVM::DIEmissionKind`.

## Integration points
The generated `Passes.h.inc` is included by all transform headers in this group. The pass names become command-line pipeline names and C API registration entries through the CMake TableGen rules.

## Risks
Option enum spelling and default expressions must remain valid C++ in generated code. `LLVMUseDefaultVisibilityPass` intentionally does not offer `default` as a replacement option in its CLI values, and `LLVMAddComdats` should only run on targets that support COMDATs.

## Test/build signals
`MLIRLLVMPassIncGen` generation is the build signal. Pass pipeline tests should verify registration names, option parsing for visibility and debug emission kind, and representative behavior for export legalization and debug scope materialization.
