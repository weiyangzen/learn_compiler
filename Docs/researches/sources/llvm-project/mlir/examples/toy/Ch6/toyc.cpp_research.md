# Research: sources/llvm-project/mlir/examples/toy/Ch6/toyc.cpp

## Purpose
Provides the chapter 6 Toy compiler executable. It parses Toy or MLIR input, runs the selected MLIR pipeline, optionally lowers to LLVM dialect or LLVM IR, and can JIT-run `main`.

## Important APIs/Data Structures
Command-line options include input filename, `-x toy|mlir`, `-emit=ast|mlir|mlir-affine|mlir-llvm|llvm|jit`, and `-opt`. Main helpers are `parseInputFile`, `loadMLIR`, `loadAndProcessMLIR`, `dumpAST`, `dumpLLVMIR`, and `runJit`.

## Control Flow
`main` parses options, handles AST dumping early, registers dialect extensions and LLVM inliner interfaces, loads the Toy dialect, loads/generates MLIR, runs a pass pipeline based on `emitAction`, then dumps MLIR, emits LLVM IR, or invokes the JIT. Lowering requests imply inlining, shape inference, canonicalization, CSE, affine lowering, and LLVM lowering.

## Dependencies
Depends on Toy parser/MLIRGen/passes/dialect, MLIR pass manager, affine/LLVM transforms, execution engine, LLVM ORC target-machine setup, and MLIR-to-LLVM translation registration.

## Integration Points
This is the user-facing driver that connects all chapter 6 components. It calls `createShapeInferencePass`, `createLowerToAffinePass`, and `createLowerToLLVMPass`.

## Risks
Emit action ordering is encoded by enum comparisons; adding enum values can change pipeline behavior. JIT uses `assert` for engine creation. The pipeline assumes `main` survives as the callable entry and that inlining removes non-main functions before affine lowering.

## Test/Build Signals
Build target should link all MLIR libraries required by the pass pipeline and execution engine. Behavioral checks are `-emit=ast`, `-emit=mlir`, `-emit=mlir-affine`, `-emit=mlir-llvm`, `-emit=llvm`, and `-emit=jit` tutorial runs.
