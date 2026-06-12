# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/PDLLServer.cpp

## Purpose
This file implements the semantic core of the PDLL language server. It parses open PDLL documents, reports diagnostics, indexes definitions and references, resolves includes, computes hover/symbol/completion/signature/inlay-hint responses, and generates AST/MLIR/C++ view output.

## Important APIs/data structures
`PDLIndexSymbol` and `PDLIndex` map AST declarations and ODS operations to half-open source intervals using `llvm::IntervalMap`. `PDLDocument` owns a `SourceMgr`, `ods::Context`, `ast::Context`, parsed `ast::Module`, index, include list, and per-document feature methods. `LSPCodeCompleteContext` and `LSPSignatureHelpContext` specialize PDLL parser code-completion callbacks into LSP completion/signature responses. `PDLTextFileChunk` and `PDLTextFile` support files split by `kDefaultSplitMarker`. `PDLLServer::Impl` stores a compilation database and a URI-keyed `StringMap` of open files.

## Control Flow
Opening a document builds extra include directories from CLI options and the compilation database, then constructs a `PDLTextFile`. Each text file splits the contents into PDLL chunks, parses each chunk into a `PDLDocument`, adjusts diagnostics by chunk line offsets, and records total lines. Query methods find the relevant chunk, convert LSP positions to `SMLoc`, delegate to the chunk document, and adjust returned ranges back to file coordinates. Parsing installs a diagnostic handler that converts PDLL AST diagnostics to LSP diagnostics and initializes the symbol index only after successful parsing. Completion and signature help rerun parsing with a parser callback context at the requested location.

## Dependencies
The implementation depends on PDLL AST, parser, code-completion, ODS, MLIR and C++ codegen, MLIR LSP support utilities, compilation database support, source-manager include helpers, LLVM interval maps/string maps/string sets, path/filesystem utilities, virtual filesystem, and LLVM LSP protocol types.

## Integration Points
`LSPServer.cpp` delegates every PDLL LSP request to this class. `MlirPdllLspServerMain.cpp` feeds compilation database and include options. PDLL parser callbacks, ODS operation metadata, `MemoryBuffer`/`SourceMgr`, and codegen functions form the internal integration path. Include links and include hovers rely on `lsp-server-support/SourceMgrUtils`.

## Risks
The interval map intentionally skips overlapping inserts, so ambiguous source ranges may not all be queryable. Reparse-on-completion/signature can be expensive for large files. Split-file handling requires careful line-offset adjustment for diagnostics, edits, symbols, links, hovers, and hints. Diagnostics from included files are filtered out for the main URI, which may hide include errors from clients without separate document state. The implementation uses real filesystem include resolution, so VFS/editor-unsaved includes may be limited.

## Test/build signals
Relevant tests should cover parse diagnostics, include links, go-to-definition/reference for local decls and ODS operations, hover rendering for variables/patterns/constraints/rewrites/ops, completion categories, signature help, inlay hints, `pdll/viewOutput`, and split-input line offset behavior. Build coverage requires PDLL parser, ODS, codegen, LSP support, and compilation database libraries.
