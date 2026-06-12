# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/Protocol.h

## Purpose
This header declares MLIR-specific LSP protocol extension payloads used for bytecode conversion requests and responses.

## Important APIs/data structures
`llvm::lsp::MLIRConvertBytecodeParams` contains a single `URIForFile uri` for the input document or bytecode file. `llvm::lsp::MLIRConvertBytecodeResult` contains `std::string output`.

The header declares `fromJSON` for request parsing and `toJSON` for result serialization.

## Control Flow
There is no executable control flow in the header. It defines the schema that `Protocol.cpp` implements and that `LSPServer.cpp` uses when registering custom methods.

## Dependencies
The header depends on `llvm/Support/LSP/Protocol.h` for `URIForFile` and common LSP support types.

## Integration Points
These structs are tied to `mlir/convertFromBytecode` and `mlir/convertToBytecode` in the LSP server. They let LLVM’s LSP message handler marshal MLIR-specific requests without embedding raw JSON handling in server logic.

## Risks
The result uses an untyped string for both textual MLIR and base64 bytecode. Client code must distinguish interpretation by method. Schema expansion would need coordinated updates in clients and server serialization.

## Test/build signals
Builds validate namespace and declaration consistency. Protocol and LSP conversion tests should verify JSON field names and behavior for custom URI schemes.
