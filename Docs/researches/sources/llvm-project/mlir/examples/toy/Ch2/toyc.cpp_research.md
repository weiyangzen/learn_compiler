# Research: sources/llvm-project/mlir/examples/toy/Ch2/toyc.cpp

## Purpose
Defines the Ch2 Toy compiler driver, adding MLIR emission and MLIR input parsing to the Ch1 AST-dump workflow.

## Important APIs/Data Structures
- Command-line options: positional `inputFilename`, `-x` input kind (`toy` or `mlir`), and `-emit` action (`ast` or `mlir`).
- `parseInputFile()` loads Toy source into `LexerBuffer` and `Parser`.
- `dumpAST()` parses Toy source and calls `dump()`.
- `dumpMLIR()` creates an `MLIRContext`, loads `ToyDialect`, lowers Toy AST with `mlirGen`, or parses `.mlir` input with `parseSourceFile`.

## Control Flow
`main()` registers MLIR/LLVM command-line options and dispatches by `-emit`. MLIR dumping branches between Toy-source lowering and MLIR-source parsing based on `-x mlir` or filename suffix. Parsed/lowered modules are dumped directly.

## Dependencies
Depends on Toy AST, dialect, lexer, MLIRGen, parser, MLIR context/parser/ASM support, LLVM command-line and memory-buffer utilities, and source manager support for `.mlir` parsing.

## Integration Points
This is the user-facing Ch2 executable. It connects Toy parsing to MLIR generation and can also round-trip textual MLIR using the loaded Toy dialect.

## Risks
The `inputType` command description says output rather than input, which is cosmetic but confusing. Filename suffix can select MLIR mode even when `-x toy` is not explicit. The driver dumps modules to stderr via `dump()`, so tests must capture the correct stream.

## Test/Build Signals
Smoke tests are `toyc-ch2 -emit=ast input.toy`, `toyc-ch2 -emit=mlir input.toy`, and `toyc-ch2 -x mlir -emit=mlir input.mlir`. Expected failures include bad files, parse errors, and MLIR parser failures with return codes `6`, `1`, or `3` depending on path.
