# Research: sources/llvm-project/mlir/include/mlir/Support/ToolUtilities.h

## Purpose
This header declares common buffer processing helpers for MLIR command-line tools, especially split-input-file style workflows.

## Important APIs/Data Structures
`ChunkBufferHandler` processes a chunk buffer, the original source buffer reference, and an output stream. `NoSourceChunkBufferHandler` omits the source reference. `kDefaultSplitMarker` is `// -----`. Two overloads of `splitAndProcessBuffer` split a memory buffer on a marker, process each chunk, and merge outputs with an optional output marker.

## Control Flow
A tool reads an input buffer and calls `splitAndProcessBuffer`. The helper splits on the marker unless the marker is empty, wraps each piece in a memory buffer, invokes the callback, writes separators between processed outputs, and returns failure if any chunk fails.

## Dependencies
It depends on `LLVM.h`, LLVM STL extras, `StringRef`, and forward-declared memory buffer types.

## Integration Points
This is used by MLIR tools and tests to support many independent test cases in one file, matching the common `// -----` split convention.

## Risks
Callbacks receive owning chunk buffers; they must not retain references past the callback unless ownership is transferred. Empty markers alter split behavior. Output marker placement must be stable for FileCheck-based tests.

## Test/Build Signals
Tests should cover split and non-split inputs, custom markers, empty marker behavior, callback failure propagation, source buffer reference availability, and output separator formatting.
