# Research: sources/llvm-project/orc-rt/unittests/AllocActionTestUtils.h

## Purpose
Provides reusable test helpers for constructing serialized `AllocAction` values.

## Important APIs and Data Structures
The main helper is `MakeAllocAction<SPSArgTs...>`, which combines SPS signatures, wrapper-function buffers, and optional serialized arguments.

## Control Flow
Tests instantiate the helper with SPS argument tags, serialize arguments into a buffer, and receive an `AllocAction` suitable for finalization/deallocation scenarios.

## Dependencies
Depends on `SimplePackedSerializationTestUtils.h`, `AllocAction.h`, and `<optional>`.

## Integration Points
Shared by AllocAction and SPSAllocAction tests to keep action construction consistent.

## Risks
Risks include helper signatures drifting from production `AllocAction` serialization and tests hiding invalid construction by over-abstracting setup.

## Test and Build Signals
Signals are successful compilation of tests that instantiate `MakeAllocAction` with different SPS argument lists.
