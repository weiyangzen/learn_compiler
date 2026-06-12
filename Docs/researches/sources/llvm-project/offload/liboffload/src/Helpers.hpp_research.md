# Research: sources/llvm-project/offload/liboffload/src/Helpers.hpp

## Purpose
This header implements reusable helpers for liboffload `getInfo`-style APIs that need to return a typed value, array, or string plus an optional size result.

## Important APIs/Data Structures
`getInfoImpl` is the generic template that checks output pointers, validates buffer size, writes the value, and optionally returns the required size. `getInfo` handles scalar typed writes, `getInfoArray` handles contiguous arrays via `memcpy`, and `getInfoString` writes a null-terminated string. `InfoWriter` wraps a `(Size, Target, SizeRet)` tuple and exposes `write`, `writeArray`, and `writeString`.

## Control Flow
The common path rejects calls where both value and size outputs are null, rejects too-small buffers when a value output is requested, writes the payload, then fills the size output if present. Size-only queries pass a null value pointer and a non-null size pointer.

## Dependencies
The helper depends on generated `OffloadAPI.h`, `OffloadError.h`, LLVM `Error`, `llvm::StringRef`, and `<cstring>` for array copies.

## Integration Points
`OffloadImpl.cpp` uses `InfoWriter` for platform, device, memory, queue, event, and symbol info queries. It centralizes size validation so individual query implementations only need switch logic and type selection.

## Risks
The scalar writer casts `void *` to `T *`, so callers must provide storage aligned and sized for the requested type. `getInfoString` copies `Value.size() + 1` bytes from `Value.data()`, so callers must pass string refs backed by null-terminated storage. The helper returns an error if both outputs are null, which must match generated API contracts.

## Test/Build Signals
Compilation validates template use across all `getInfo` call sites. Focused tests should exercise size-only queries, exact-size writes, too-small buffers, null-output errors, scalar values, arrays, and strings.
