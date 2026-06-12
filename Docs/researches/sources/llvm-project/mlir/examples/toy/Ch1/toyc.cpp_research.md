# Research: sources/llvm-project/mlir/examples/toy/Ch1/toyc.cpp

## Purpose
Defines the Ch1 Toy compiler executable entry point. This chapter only parses Toy source and optionally dumps the AST, establishing the front-end command-line flow before MLIR generation is introduced.

## Important APIs/Data Structures
- Command-line option `inputFilename` selects a Toy file or stdin.
- `emitAction` currently supports `-emit=ast` through the `DumpAST` enum value.
- `parseInputFile()` loads input with `llvm::MemoryBuffer::getFileOrSTDIN`, constructs `LexerBuffer` and `Parser`, and returns `ModuleAST`.
- `main()` parses LLVM command-line options, builds the AST, and dispatches to `toy::dump`.

## Control Flow
The executable always parses the input first. If parsing fails, it returns `1`. With `-emit=ast`, it dumps the parsed module and exits `0`; otherwise it emits a diagnostic telling the user to provide an action and still exits `0` after successful parsing.

## Dependencies
Depends on Toy AST, lexer, and parser headers plus LLVM command-line, memory-buffer, error, string, and raw output support. It does not depend on MLIR in Ch1.

## Integration Points
This is the user-facing binary for Ch1, produced by the chapter CMake target outside the listed file. It connects the source buffer abstraction to the lexer/parser and exposes the AST dumper for tutorial tests and examples.

## Risks
Because parsing occurs before action dispatch, invoking the tool without `-emit=ast` still requires valid input. The default no-action case reports a diagnostic but returns success, which can surprise automated checks expecting nonzero for missing action. File-open errors are reported through `std::error_code` messages.

## Test/Build Signals
Primary signal is running `toyc-ch1 -emit=ast input.toy` and checking stderr for the expected AST dump. Build failures would typically come from missing Toy front-end headers or LLVM support libraries.
