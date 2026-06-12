# Research: sources/llvm-project/orc-rt/include/orc-rt/SPSMemoryFlags.h

## Purpose
Provides SimplePackedSerialization traits for memory allocation-group flags.

## Important APIs/Data Structures
Defines marker `SPSAllocGroup` and `SPSSerializationTraits<SPSAllocGroup, AllocGroup>`, using `detail::AllocGroupInternals::underlying_type`.

## Control Flow
Serialization writes the compact underlying id. Deserialization reads the id and reconstructs an `AllocGroup` through `fromId`.

## Dependencies
Depends on `MemoryFlags.h` and `SimplePackedSerialization.h`.

## Integration Points
Used by memory-map SPS interfaces to transmit segment protection/lifetime grouping.

## Risks
Deserialization accepts any underlying id without validating whether protection/lifetime bits are meaningful. Changes to `AllocGroup` packing must remain compatible with this wire representation.

## Test/Build Signals
Round-trip tests should cover all valid `MemProt` combinations and both lifetimes.
