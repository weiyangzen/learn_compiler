# Research: sources/llvm-project/mlir/lib/Target/SPIRV/Serialization/Serializer.h

## Purpose
This header declares the SPIR-V serializer that converts an `spirv::ModuleOp` into the linear 32-bit word stream required by the SPIR-V binary format. It defines the serializer surface used by implementation files and documents the logical SPIR-V module section ordering enforced by the class.

## Important APIs/data structures
Key APIs are `encodeInstructionInto`, `Serializer::serialize`, and `Serializer::collect`. The `Serializer` owns ID allocation through `getNextID`, SPIR-V section buffers such as `capabilities`, `typesGlobalValues`, `functions`, and `graphs`, and maps from MLIR entities to SPIR-V result IDs, including `typeIDMap`, `constIDMap`, `funcIDMap`, `blockIDMap`, and `valueIDMap`. It also tracks recursive struct pointer emission and long-composite continuation support.

## Control Flow
Top-level serialization calls `serialize`, which is expected to dispatch through `process*` methods for module sections, declarations, types, constants, control flow, and operations. Helper `prepare*` methods compute operands and IDs before instructions are appended to the section vectors. `collect` later concatenates the completed sections into final logical-layout order.

## Dependencies
The file depends on SPIR-V dialect ops and serialization options, MLIR builders, LLVM containers, and raw streams. It is a private implementation header paired with SPIR-V serialization implementation sources.

## Integration Points
Public integration is through `mlir/Target/SPIRV/Serialization.h` callers that instantiate serialization. Operation-specific serialization integrates with generated ODS dispatch via `dispatchToAutogenSerialization` and the templated `processOp`.

## Risks
ID `0` is reserved as an error sentinel, so missed checks can produce invalid binaries. Section order, phi fixups, recursive type ordering, and long-composite splitting are correctness-sensitive. The default templated `processOp` emits unsupported-op errors, so new SPIR-V ops need explicit or generated serialization coverage.

## Test/build signals
Build signal is successful compilation of the SPIR-V serialization library and downstream translate tools. Behavioral signals include `serialize-spirv`, SPIR-V round-trip tests, debug-info serialization tests, and tests covering large composite instructions that require continuation emission.
