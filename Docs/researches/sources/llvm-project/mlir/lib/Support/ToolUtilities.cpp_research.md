# Research: sources/llvm-project/mlir/lib/Support/ToolUtilities.cpp

## Purpose
Implements buffer splitting utilities for MLIR tools that process multiple chunks from one input file.

## Important APIs/data structures
`splitAndProcessBuffer` has overloads for handlers with and without original source buffer references. Handlers receive chunk memory buffers and output streams.

## Control Flow
If no split marker is configured, the full buffer is processed once. Otherwise the code splits on a marker prefix, detects near misses with `SourceMgr` warnings, builds sub-buffer views without copying, processes each chunk, interleaves output split markers, and returns failure if any chunk failed.

## Dependencies
Depends on `ToolUtilities.h`, MLIR LLVM support aliases, LLVM `SourceMgr`, raw streams, and memory buffer APIs.

## Integration Points
Used by MLIR command-line tools that support split-input-file style processing and output separation.

## Risks
Near misses currently warn rather than fail. Sub-buffers borrow storage from the original buffer, so original buffer lifetime is managed through `SourceMgr` ownership during processing.

## Test/build signals
Tool tests should cover no-split mode, multiple chunks, near-miss warnings, output marker interleaving, and failure aggregation.
