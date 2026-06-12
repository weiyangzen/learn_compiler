# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/Transforms/Passes.h

## Purpose
Declares inclusion and registration for LLVMIR target transform passes generated from TableGen.

## Important APIs/Data Structures
Defines `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION` before including `mlir/Target/LLVMIR/Transforms/Passes.h.inc`, then declares `LLVM::registerTargetLLVMPasses()`.

## Control Flow
Consumers include this header to access generated pass declarations and registration helpers; startup code calls `registerTargetLLVMPasses()` to register all passes in this group.

## Dependencies
Depends on `mlir/Pass/Pass.h` and the generated `Passes.h.inc` file from CMake/TableGen.

## Integration Points
Integrated by transform libraries and tools that expose `llvm-target-to-data-layout` and `llvm-target-to-target-features`.

## Risks
Generated include availability is a build-order risk. Stale declarations can occur if `Passes.td` and implementations diverge.

## Test/Build Signals
Signals include successful pass header generation, compilation of pass constructors/registration, and command-line pass availability tests.
