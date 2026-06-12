# Research: sources/llvm-project/orc-rt/include/orc-rt/SPSAllocAction.h

## Purpose
Adds SimplePackedSerialization support for allocation actions and action pairs.

## Important APIs/Data Structures
Defines marker types `SPSAllocAction` and `SPSAllocActionPair`, serialization traits for `AllocAction` and `AllocActionPair`, `AllocActionSPSDeserializer`, and `SPSAllocActionFunction`.

## Control Flow
Serialization encodes an action as an executor address for the function pointer plus a wrapper-function buffer. Deserialization restores the function pointer and argument buffer. `SPSAllocActionFunction::handle` deserializes SPS arguments before applying an allocation-action handler.

## Dependencies
Depends on `AllocAction.h`, `SPSWrapperFunctionBuffer.h`, and `SimplePackedSerialization.h`.

## Integration Points
Used to send memory finalize/deallocate actions through ORC-RT's SPS protocol.

## Risks
Serializing function pointers as addresses assumes same executor address interpretation at deserialization time. A deserialization failure becomes an out-of-band wrapper error in the action handler path.

## Test/Build Signals
SPS round-trip tests for action and action pairs should validate pointer and buffer preservation.
