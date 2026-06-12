# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/MLIRServer.cpp

## Purpose
This file implements MLIR-specific language-server semantics: parsing open documents, producing diagnostics, resolving definitions/references, hover text, document symbols, completions, quick fixes, and bytecode/text conversion.

## Important APIs/data structures
Private helpers convert source locations and diagnostics into LSP objects. `MLIRDocument` represents one parsed MLIR chunk with an `AsmParserState`, parsed IR `Block`, `FallbackAsmResourceMap`, `SourceMgr`, and workspace root. `MLIRTextFileChunk` wraps a document with a line offset. `MLIRTextFile` owns an `MLIRContext`, file contents, version, total line count, and chunks split by the default split marker.

`LSPCodeCompleteContext` adapts `AsmParserCodeCompleteContext` callbacks into LSP `CompletionItem`s. `MLIRServer::Impl` stores the dialect registry callback, open files map, and workspace root.

## Control Flow
Document updates construct an `MLIRTextFile`, which creates an `MLIRContext`, allows unregistered dialects, splits the file, parses each chunk into `MLIRDocument`, and adjusts diagnostics by chunk offset.

`MLIRDocument` parses text with `parseAsmSourceFile` and records parser state. Location and reference queries walk operation, result, block, block argument, symbol-use, attribute-alias, and type-alias definitions. Hover queries use the same parser state and print operation generic forms, result types, block predecessor/successor details, argument types, and alias values.

Document symbols recurse through parsed operations, creating hierarchical symbols for symbol operations and symbol tables. Completion reparses around the requested location with `LSPCodeCompleteContext`. Quick fixes generate `expected-*` diagnostic comments for MLIR diagnostics and related notes. Bytecode conversion either base64-encodes bytecode from a single parsed top-level operation or parses bytecode from disk and prints text.

## Dependencies
The implementation depends on MLIR parser, IR, bytecode writer, `AsmParserState`, source-manager diagnostics, symbol and function interfaces, LLVM LSP protocol/error support, JSON URI handling, and support utilities such as base64 encoding.

## Integration Points
`LSPServer.cpp` calls this class for all LSP methods. `MlirLspServerMain.cpp` supplies a dialect registry function. The file integrates with `Protocol.h` for MLIR bytecode conversion result types and with LSP support utilities for source ranges.

## Risks
All open documents are reparsed on every full-document update. Split-file line offset adjustments touch diagnostics, hovers, locations, symbols, and edits, so off-by-one errors are high risk. Bytecode conversion requires a single top-level operation and rejects split files. Completion behavior depends on parser recovery and available dialect registry contents.

## Test/build signals
Tests should cover parser diagnostics, chunked files, go-to-definition, references, hover for operations/results/blocks/aliases, hierarchical symbols, completion categories, expected-diagnostic code actions, and both bytecode conversion directions. Build signal comes from `MLIRLspServerLib`.
