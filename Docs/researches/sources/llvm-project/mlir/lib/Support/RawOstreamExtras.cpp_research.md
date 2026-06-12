# Research: sources/llvm-project/mlir/lib/Support/RawOstreamExtras.cpp

## Purpose
Provides an MLIR helper for a thread-local null output stream.

## Important APIs/data structures
`mlir::thread_safe_nulls()` returns a reference to a `thread_local llvm::raw_null_ostream`.

## Control Flow
The function lazily uses the thread-local static stream and returns it for discard output on the current thread.

## Dependencies
Depends on `RawOstreamExtras.h` and LLVM raw ostream.

## Integration Points
Useful for APIs requiring a `raw_ostream &` when output should be suppressed safely across threads.

## Risks
The stream is per-thread; callers must not store references beyond thread lifetime expectations.

## Test/build signals
Build coverage is usually sufficient; concurrency-sensitive tests can validate no shared stream state across threads.
