# Research: sources/llvm-project/mlir/include/mlir/Support/RawOstreamExtras.h

## Purpose
This header declares extra raw stream utilities used by MLIR.

## Important APIs/Data Structures
`thread_safe_nulls()` returns a `llvm::raw_ostream &` that discards output like `llvm::nulls`, but is intended to be safe for concurrent use.

## Control Flow
Callers request the stream and write to it when they need to suppress output from code paths that still require a stream reference. The implementation supplies a sink that can tolerate multi-threaded writes.

## Dependencies
It forward declares `llvm::raw_ostream` and does not include the full stream header.

## Integration Points
This is useful in diagnostics, debugging, timing, or pass infrastructure where APIs require a stream but output should be ignored without introducing thread races.

## Risks
The function returns a reference to shared state; the implementation must guarantee lifetime and synchronization. It should not be used when callers rely on stream position or buffering side effects.

## Test/Build Signals
Tests should compile with only the forward declaration visible, write from multiple threads to the returned stream, and verify no crashes or data races under thread sanitizer.
