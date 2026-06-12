# Research: sources/llvm-project/orc-rt/include/orc-rt/span.h

## Purpose
Provides a minimal `span` view type and `dynamic_extent` constant for ORC-RT code that needs non-owning contiguous buffers without depending on C++20 `std::span`.

## Important APIs and Data Structures
The `span<T, Extent>` template stores a pointer and size and exposes `data`, `size`, `empty`, `begin`, and `end`. `dynamic_extent` is the sentinel for runtime-sized spans.

## Control Flow
Callers construct spans from a pointer and size, then pass them into serialization or buffer APIs. The span never owns the referenced memory and does not enforce bounds beyond stored size metadata.

## Dependencies
Depends on `<cstddef>`, `<limits>`, and type traits. It is used by `SimplePackedSerialization` for sequence serialization over contiguous memory.

## Integration Points
SPS traits serialize spans as sequences, making this header part of the wrapper-function wire path for byte buffers and typed arrays.

## Risks
Risks include dangling references, constness mistakes for writable spans, and assuming fixed-extent behavior beyond what this minimal implementation supports.

## Test and Build Signals
Build signals are successful header instantiation. Runtime signals include span unit tests and SPS sequence tests for string/vector/span data.
