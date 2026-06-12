# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/Transforms/AddComdats.cpp

## Purpose
This file implements a pass that adds LLVM comdat selectors for `linkonce` and `linkonce_odr` LLVM functions. The pass prepares MLIR LLVM dialect modules for LLVM IR semantics where such functions commonly need comdat grouping.

## Important APIs/data structures
The main pass class is `AddComdatsPass`, generated from `LLVMAddComdatsBase`. The helper `addComdat` creates or reuses an `LLVM::ComdatOp` named `__llvm_comdat`, inserts an `LLVM::ComdatSelectorOp` named after the function, and sets the function's comdat symbol reference attribute. It uses `SymbolTable`, `OpBuilder`, `ModuleOp`, `LLVM::LLVMFuncOp`, and `LLVM::comdat::Comdat::Any`.

## Control Flow
`runOnOperation` walks top-level `LLVM::LLVMFuncOp` operations in the module body. For functions with `Linkonce` or `LinkonceODR` linkage, it lazily constructs a `SymbolTable` and calls `addComdat`. `addComdat` ensures the module-level comdat op exists at the start of the module, creates a selector in the comdat body, and updates the function attribute.

## Dependencies
The pass depends on the LLVM dialect, MLIR pass infrastructure, generated pass declarations, and symbol table support from the IR layer. It is compiled into the LLVMIR transforms library.

## Integration Points
This pass is intended to run before LLVM IR export or object generation when linkonce semantics need explicit comdat metadata. The symbol reference it installs is consumed by LLVM dialect translation.

## Risks
The pass unconditionally creates a selector with the function symbol name and does not check for an existing selector with the same name, so repeated pass execution can risk duplicate symbols unless upstream symbol insertion handles uniquing or tests prevent reruns. The shared comdat name is fixed as `__llvm_comdat`, which could collide with user-authored symbols. Only top-level module body functions are considered.

## Test/build signals
Useful tests run the pass on modules with `linkonce`, `linkonce_odr`, and other linkages and check comdat creation and function attributes. Re-running the pass on already annotated IR is an important idempotence signal. Build coverage comes through `MLIRLLVMIRTransforms`.
