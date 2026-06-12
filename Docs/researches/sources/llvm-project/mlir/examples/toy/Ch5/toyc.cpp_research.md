# Research: sources/llvm-project/mlir/examples/toy/Ch5/toyc.cpp

## Purpose
Provides the Chapter 5 Toy compiler driver. It adds affine lowering support to the earlier Toy parsing, MLIR generation, optimization, and dumping flow.

## Important APIs/data structures
Important functions are `parseInputFile`, `loadMLIR`, `dumpMLIR`, `dumpAST`, and `main`. CLI state includes `inputFilename`, `inputType`, `emitAction` with `DumpMLIRAffine`, and `enableOpt`.

## Control flow
Toy input is parsed to AST and lowered to MLIR; MLIR input is parsed directly. `dumpMLIR` registers func extensions, loads the Toy dialect, builds a pass manager, and runs inlining/shape inference/canonicalization/CSE when optimizing or lowering. For `-emit=mlir-affine`, it adds Toy-to-affine lowering, post-lowering cleanup, and optional affine loop optimizations before dumping.

## Dependencies
Depends on Toy parser, MLIRGen, dialect and passes; MLIR func extensions, affine transforms, all dialect registration, parser, pass manager, transforms; and LLVM command-line/source-manager utilities.

## Integration points
This is the executable integration point for Chapter 5. It connects frontend parsing, Toy IR, high-level optimization, and affine/memref partial lowering.

## Risks
Affine lowering assumes the prior pipeline has inlined callees and inferred all shapes. Default no-action mode prints an error but exits 0. The context registers func extensions and Toy dialect, while lower-to-affine pass declares dependent dialects.

## Test/build signals
Smoke tests are `toyc-ch5 -emit=ast`, `-emit=mlir`, `-emit=mlir -opt`, and `-emit=mlir-affine`, including both Toy and `.mlir` inputs.
