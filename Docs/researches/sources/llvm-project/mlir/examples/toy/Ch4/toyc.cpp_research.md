# Research: sources/llvm-project/mlir/examples/toy/Ch4/toyc.cpp

## Purpose
Provides the Chapter 4 Toy compiler executable entry point. It reads Toy or MLIR input, optionally builds the Toy AST and MLIR module, runs high-level optimization passes, and dumps AST or MLIR.

## Important APIs/data structures
Important functions are `parseInputFile`, `loadMLIR`, `dumpMLIR`, `dumpAST`, and `main`. Command-line state includes `inputFilename`, `inputType`, `emitAction`, and `enableOpt`.

## Control flow
`main` registers MLIR command-line options, parses CLI flags, and dispatches to AST or MLIR dumping. Toy source is read through `MemoryBuffer`, lexed by `LexerBuffer`, parsed by `Parser`, and lowered through `mlirGen`. MLIR input is parsed directly. With `-opt`, the pass manager runs inlining, nested Toy shape inference, canonicalization, and CSE before dumping the module.

## Dependencies
Depends on Toy AST/Lexer/Parser/MLIRGen/Dialect/Passes and MLIR parser, verifier, diagnostics, pass manager, transforms, and LLVM command-line/source-manager utilities.

## Integration points
This is the user-facing integration for Chapter 4. It wires together parsing, AST dumping, MLIR generation, dialect loading, and the optimization pipeline.

## Risks
Default action only prints an error but exits 0. File extension inference treats non-`.mlir` inputs as Toy unless `-x mlir` is set. Optimization assumes inlining and shape inference can fully resolve relevant dynamic tensor shapes.

## Test/build signals
Signals include `toyc-ch4 -emit=ast`, `toyc-ch4 -emit=mlir`, `toyc-ch4 -emit=mlir -opt`, parsing `.mlir` with `-x mlir`, and pass-manager CLI option handling.
