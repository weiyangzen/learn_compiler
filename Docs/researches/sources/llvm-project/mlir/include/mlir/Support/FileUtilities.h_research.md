# Research: sources/llvm-project/mlir/include/mlir/Support/FileUtilities.h

## Purpose
This header declares common MLIR file opening helpers for tool input and output.

## Important APIs/Data Structures
`openInputFile(StringRef, std::string *)` opens a file for reading and returns `std::unique_ptr<llvm::MemoryBuffer>`. An overload accepts `llvm::Align` for buffer alignment. `openOutputFile(StringRef, std::string *)` opens a write destination and returns `std::unique_ptr<llvm::ToolOutputFile>`.

## Control Flow
Tool code calls an opener with a file name. On success it receives the owning LLVM file abstraction. On failure it receives null and optionally an explanatory error string through `errorMessage`.

## Dependencies
It forward declares LLVM `Align`, `MemoryBuffer`, `ToolOutputFile`, and `StringRef`, and uses C++ `memory` and `string`.

## Integration Points
MLIR command-line tools and tests use these helpers to standardize stdin/stdout or path handling and error reporting around LLVM support classes.

## Risks
Callers must check for null before using returned buffers or files. Output files generally need `keep()` semantics in implementation or caller code to commit writes. Alignment overloads must preserve LLVM `MemoryBuffer` assumptions.

## Test/Build Signals
Tests should cover opening existing files, missing files with error messages, aligned input buffers, output file creation, and standard input/output sentinel behavior if supported by implementation.
