# Research: sources/llvm-project/mlir/examples/toy/Ch7/toyc.cpp

## Purpose
Provides the chapter 7 Toy compiler driver. It supports AST dumps, MLIR generation/loading, optimization, affine lowering, LLVM dialect lowering, LLVM IR emission, and JIT execution.

## Important APIs/Data Structures
Command-line state includes input filename, `InputType`, `Action`, and `enableOpt`. Helper functions are `parseInputFile`, `loadMLIR`, `loadAndProcessMLIR`, `dumpAST`, `dumpLLVMIR`, and `runJit`.

## Control Flow
`main` parses CLI options, optionally dumps AST, registers dialect extensions and LLVM inliner interface, loads `ToyDialect`, then loads and processes MLIR. The pipeline conditionally runs inlining, canonicalization, shape inference, CSE, affine lowering, affine optimizations, LLVM lowering, and debug scope creation before dumping or executing.

## Dependencies
Depends on Toy parser/AST/MLIRGen/dialect/passes, MLIR pass manager and transforms, affine passes, LLVM dialect passes, execution engine, LLVM target setup, and MLIR LLVM IR translation registration.

## Integration Points
This is the executable entry for all Ch7 components. It differs from Ch6 by running a canonicalizer before shape inference, which helps fold struct constants/accesses before tensor-only shape inference and lowering.

## Risks
Enum ordering controls which pipeline stages run; inserting new actions can alter behavior. MLIRGen source-order constraints for functions/structs surface through this driver. JIT engine creation is asserted rather than gracefully reported.

## Test/Build Signals
Signals include `toyc-ch7` building and modes `-emit=ast`, `-emit=mlir`, `-emit=mlir-affine`, `-emit=mlir-llvm`, `-emit=llvm`, and `-emit=jit` working on tensor and struct tutorial examples.
