# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/LSPServer.cpp

## Purpose
This file implements the JSON-RPC/LSP transport-facing layer for `mlir-pdll-lsp-server`. It translates standard LSP requests and notifications into calls on `PDLLServer`, advertises server capabilities, publishes diagnostics, and owns the server main loop through `runPdllLSPServer`.

## Important APIs/data structures
The anonymous `LSPServer` struct stores references to a `PDLLServer` and `llvm::lsp::JSONTransport`, plus an outgoing `PublishDiagnosticsParams` notification and a shutdown flag. Handler methods cover initialization, open/change/close, definition/reference lookup, document links, hover, document symbols, completion, signature help, inlay hints, and the custom `pdll/viewOutput` request. `runPdllLSPServer` is the exported API declared in the companion header.

## Control Flow
Initialization builds a JSON capabilities object with incremental text sync, completion trigger/commit characters, signature help triggers, definitions, references, links, hover, symbols, and inlay hints. Document notifications create or update `PublishDiagnosticsParams`, delegate parsing/state management to `PDLLServer`, then publish collected diagnostics. Query handlers allocate the result container, call the matching `PDLLServer` method, and reply. `runPdllLSPServer` registers each method/notification with `MessageHandler`, binds diagnostics as an outgoing notification, then runs the transport and returns success only if a shutdown request was observed.

## Dependencies
The file depends on `PDLLServer.h`, PDLL-specific protocol types from `Protocol.h`, and LLVM LSP support headers for protocol types, logging, transport, callbacks, and message handling. It does not parse PDLL itself; all language semantics are delegated.

## Integration Points
This is the integration boundary between editor clients and the PDLL semantic server. It is called by `MlirPdllLspServerMain.cpp` after command-line options and transport are configured. The custom `pdll/viewOutput` method depends on `PDLLViewOutputParams` and `PDLLViewOutputResult` JSON conversions in `Protocol.cpp`.

## Risks
The capabilities object must remain consistent with the handlers actually registered below; advertising unsupported features would produce client-visible failures. Diagnostics are only sent in response to open/change/close, so stale diagnostics depend on correct version handling in `PDLLServer`. The final success value is `success(shutdownRequestReceived)`, so transport EOF before shutdown is treated as failure.

## Test/build signals
Build coverage comes from the PDLL LSP server library or binary linking this file. Lit-style tests can use the `-lit-test` transport mode from the main file and assert JSON responses for initialization, diagnostics, and `pdll/viewOutput`. Runtime failures should surface as logged transport errors or malformed LSP replies.
