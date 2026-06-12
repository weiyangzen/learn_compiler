# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/Protocol.h

## Purpose
This header declares PDLL-specific LSP extension protocol types. It augments the standard LLVM LSP protocol with the custom request used to view generated PDLL output.

## Important APIs/data structures
`PDLLViewOutputKind` enumerates `AST`, `MLIR`, and `CPP` output modes. `PDLLViewOutputParams` contains a document URI and requested kind. `PDLLViewOutputResult` contains the generated output string. The header declares `fromJSON` for the enum and params and `toJSON` for the result.

## Control Flow
The header has no runtime control flow. It defines the C++ data model that the LSP message handler uses when decoding `pdll/viewOutput` requests and encoding responses.

## Dependencies
It depends on `llvm/Support/LSP/Protocol.h` for `URIForFile` and JSON protocol integration. JSON conversion implementations are in `Protocol.cpp`.

## Integration Points
`LSPServer.cpp` uses these types in `onPDLLViewOutput`. `PDLLServer.h` and `PDLLServer.cpp` use `PDLLViewOutputKind` and `PDLLViewOutputResult` to generate AST, MLIR, or C++ views.

## Risks
Enum spelling in JSON is part of the editor-facing contract. Adding a new output kind requires updating both this header and `Protocol.cpp`, plus the server implementation that generates output.

## Test/build signals
Build signals include successful overload discovery for `fromJSON`/`toJSON` by LLVM's LSP JSON machinery. Protocol tests should send `"ast"`, `"mlir"`, and `"cpp"` and reject unsupported strings.
