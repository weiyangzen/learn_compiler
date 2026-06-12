# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/Protocol.cpp

## Purpose
This file implements JSON serialization support for the PDLL-specific LSP extension protocol declared in `Protocol.h`.

## Important APIs/data structures
`fromJSON(const llvm::json::Value &, PDLLViewOutputKind &, llvm::json::Path)` maps string values to `AST`, `MLIR`, or `CPP`. `fromJSON` for `PDLLViewOutputParams` uses `llvm::json::ObjectMapper` to require `uri` and `kind`. `toJSON(const PDLLViewOutputResult &)` returns an object with an `output` field. A local `mapOptOrNull` helper exists but is unused in this file.

## Control Flow
Enum decoding checks whether the JSON value is a string and compares it against `ast`, `mlir`, and `cpp`. Params decoding succeeds only when both expected fields decode. Result encoding is a direct object construction.

## Dependencies
The file depends on `Protocol.h`, MLIR support aliases, LLVM error handling, and LLVM JSON support.

## Integration Points
The LLVM LSP `MessageHandler` uses these overloads when invoking `LSPServer::onPDLLViewOutput`. `PDLLServer.cpp` returns `PDLLViewOutputResult`, which this file serializes back to clients.

## Risks
The unused `mapOptOrNull` helper may be leftover protocol utility code; it is harmless but can trigger cleanup questions. Enum parsing returns `false` without emitting custom diagnostics, so client-visible decode errors depend on generic JSON path reporting.

## Test/build signals
Build coverage verifies overload signatures match LLVM JSON expectations. Protocol tests can validate exact output object shape and failure on unknown `kind` values.
