# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/Protocol.cpp

## Purpose
This file implements JSON serialization support for MLIR-specific LSP protocol extensions.

## Important APIs/data structures
`fromJSON(const llvm::json::Value &, MLIRConvertBytecodeParams &, llvm::json::Path)` parses request parameters and maps the `uri` field. `toJSON(const MLIRConvertBytecodeResult &)` serializes conversion output as a JSON object with an `output` field.

## Control Flow
Parameter parsing constructs an `llvm::json::ObjectMapper` and requires mapping the `uri` key into `URIForFile`. Result serialization builds a JSON object directly from the result string.

## Dependencies
The file depends on local `Protocol.h` and LLVM JSON support. The data types themselves come from `llvm::lsp` namespace declarations in the header.

## Integration Points
`LSPServer.cpp` registers `mlir/convertFromBytecode` and `mlir/convertToBytecode` methods using these types. LLVM LSP message handling relies on these conversion functions to decode requests and encode replies.

## Risks
The protocol shape is intentionally minimal. Any client/server mismatch on field names, URI scheme support, or output encoding will surface at request parse or client interpretation time. `output` carries text for bytecode-to-text and base64 for text-to-bytecode, so clients must know method semantics.

## Test/build signals
Protocol tests should parse requests with valid and invalid `uri` fields and verify response JSON shape. End-to-end bytecode conversion LSP tests are the strongest signal.
