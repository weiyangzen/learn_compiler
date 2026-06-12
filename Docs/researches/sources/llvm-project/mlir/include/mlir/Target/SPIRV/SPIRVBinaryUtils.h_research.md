# Research: sources/llvm-project/mlir/include/mlir/Target/SPIRV/SPIRVBinaryUtils.h

## Purpose
Declares shared constants and helpers for SPIR-V binary module encoding and decoding.

## Important APIs/Data Structures
Constants include `kHeaderWordCount`, `kMagicNumber`, `kGeneratorNumber`, `kMaxWordCount`, and `kMaxLiteralWordCount`. APIs include `appendModuleHeader`, `getPrefixedOpcode`, `encodeStringLiteralInto`, inline `decodeStringLiteral`, and `getContinuationOpcode` for long composite continuation ops.

## Control Flow
Serialization uses the helpers to write headers, word-count-prefixed opcodes, and padded string literals. Deserialization uses string decoding and continuation-op recognition when reading instruction streams.

## Dependencies
Depends on SPIR-V enum definitions, MLIR support aliases, Cstdint, and optional.

## Integration Points
Integrated by SPIR-V serializer/deserializer implementations and any code dealing with raw SPIR-V words.

## Risks
String decoding assumes valid null-terminated words in bounds. Word-count limits and continuation opcode handling must track SPIR-V spec and extensions.

## Test/Build Signals
Signals include SPIR-V binary utility tests, serializer/deserializer round trips, long composite tests, and validation against external SPIR-V tools.
