# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/CodeGen/MLIRGen.h

## Purpose

`MLIRGen.h` declares the PDLL-to-MLIR PDL lowering entry point. It turns a parsed PDLL AST module into an MLIR `ModuleOp` containing PDL pattern IR.

## Important APIs and Data Structures

- `codegenPDLLToMLIR(MLIRContext *, const ast::Context &, const llvm::SourceMgr &, const ast::Module &)` returns `OwningOpRef<ModuleOp>`.
- `MLIRContext` owns MLIR dialect/type/attribute state.
- `ast::Context` owns PDLL AST allocations and type storage.
- `SourceMgr` provides source locations for diagnostics and location mapping.

## Control Flow

After parsing succeeds, callers invoke this function with the MLIR context, AST context, source manager, and AST module. The generator walks the AST, maps PDLL constructs to PDL/PDLInterp-style MLIR operations, and returns an owning module reference or null-like failure state.

## Dependencies

The header forward-declares LLVM `SourceMgr`, MLIR `MLIRContext`, `ModuleOp`, `OwningOpRef`, and PDLL AST context/module classes.

## Integration Points

This is the central bridge between the PDLL frontend and MLIR pattern infrastructure. `CPPGen.h` may consume both the original AST and the generated module. PDLL command-line tools and LSP diagnostics rely on this stage to validate semantic lowering.

## Risks

Source locations and AST context lifetimes must outlive generation. Missing dialect registration in the MLIR context can make generated operations invalid. Any mismatch between AST type refinement and generated PDL constraints can change pattern semantics.

## Test and Build Signals

Signals include PDLL parser/codegen tests, verifier-clean generated `ModuleOp` values, source-location diagnostic tests, and end-to-end pattern tests where generated PDL matches and rewrites expected MLIR.
