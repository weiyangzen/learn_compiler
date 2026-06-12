# Research: sources/llvm-project/orc-rt/include/orc-rt/SPSWrapperFunctionBuffer.h

## Purpose
Adds SimplePackedSerialization support for `WrapperFunctionBuffer`.

## Important APIs/Data Structures
Defines marker `SPSWrapperFunctionBuffer` and `SPSSerializationTraits<SPSWrapperFunctionBuffer, WrapperFunctionBuffer>`.

## Control Flow
Serialization writes a `uint64_t` size followed by raw buffer bytes. Deserialization reads the size, allocates a `WrapperFunctionBuffer`, and fills it from the input buffer.

## Dependencies
Depends on `SimplePackedSerialization.h` and `WrapperFunction.h`.

## Integration Points
Used by SPS wrapper functions and allocation action serialization to transmit arbitrary serialized byte payloads.

## Risks
Out-of-band error state is not represented; it serializes only regular data size and bytes. Very large sizes are read as `uint64_t` but passed to allocation as `size_t`, which can truncate on narrow platforms.

## Test/Build Signals
Round-trip tests should cover empty, small inline, and large heap-backed buffers.
