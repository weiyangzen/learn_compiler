# Research: sources/llvm-project/mlir/lib/Support/FileUtilities.cpp

## Purpose
Implements common MLIR helpers for opening input and output files with consistent error strings.

## Important APIs/data structures
`openInputFile` has overloads with optional alignment and returns `std::unique_ptr<llvm::MemoryBuffer>`. `openOutputFile` returns `std::unique_ptr<llvm::ToolOutputFile>`.

## Control Flow
Input opening delegates to `MemoryBuffer::getFileOrSTDIN` with binary mode and null terminator. Failures populate `errorMessage` if provided and return null. Output opening constructs a `ToolOutputFile` with `OF_None` and handles errors similarly.

## Dependencies
Depends on MLIR support declarations, LLVM alignment, memory buffers, file utilities, and tool output files.

## Integration Points
Used by MLIR command-line tools and libraries that need file/STDIN/STDOUT handling without duplicating LLVM boilerplate.

## Risks
Callers must check null returns. Output files require callers to call `keep()` elsewhere when successful output should persist.

## Test/build signals
Tests should cover STDIN behavior, missing file errors, aligned input, and output open failure diagnostics.
