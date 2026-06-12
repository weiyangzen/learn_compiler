# Research: sources/llvm-project/orc-rt/include/orc-rt/SimplePackedSerialization.h

## Purpose
Defines ORC runtime's Simple Packed Serialization type system: a compact, endian-stable serialization layer used to encode wrapper-function arguments, return values, addresses, errors, sequences, tuples, optionals, maps, and expected values.

## Important APIs and Data Structures
Key APIs are `SPSOutputBuffer`, `SPSInputBuffer`, `SPSSerializationTraits`, `SPSArgList`, `SPSSize`, `SPSEmpty`, `SPSTuple`, `SPSOptional`, `SPSSequence`, `SPSString`, `SPSMap`, `SPSExecutorAddr`, `SPSError`, `SPSExpected`, `SPSSerializableError`, and `SPSSerializableExpected`. Traits specialize serialization for arithmetic values, enums, strings, `span`, vectors, maps, tuples, pairs, `std::optional`, `ExecutorAddr`, raw pointers, `Error`, and `Expected`-like payloads.

## Control Flow
Serialization computes a byte size, allocates or appends to an output buffer, and writes primitive values in little-endian order. Deserialization consumes a bounded input buffer in the same tag order, using recursive trait composition for tuples, sequences, optionals, maps, errors, and expected values. Failure to read expected bytes returns `false` or an `Error` rather than partially exposing unchecked values.

## Dependencies
Depends on ORC runtime `Error`, `ExecutorAddress`, local `bit` endian helpers, local `span`, and standard containers/type traits. It is header-only template code, so any ABI or compile-time issue appears in downstream users that instantiate the traits.

## Integration Points
This header is the serialization contract behind `SPSWrapperFunction`, the SPS C-interface files, alloc-action serialization, wrapper-function-buffer serialization, and tests that move structured data between controller and executor. It also bridges ORC runtime errors and addresses into serialized wire forms.

## Risks
The main risks are mismatched SPS tags between caller and handler, size overflows, endian mistakes, pointer-width assumptions, optional/expected discriminant drift, and inconsistent `Error` ownership when serializing failures. Because it is template-heavy, small signature changes can cause broad compile failures or subtle ABI incompatibility with existing wrapper functions.

## Test and Build Signals
Build signals are successful compilation of all SPS wrapper and unit-test instantiations. Test signals include SimplePackedSerialization, SPSAllocAction, SPSMemoryFlags, SPSWrapperFunctionBuffer, MemoryAccessSPSCI, NativeDylibManagerSPSCI, and SimpleNativeMemoryMapSPSCI round-trip coverage, especially failure paths for malformed or mismatched buffers.
