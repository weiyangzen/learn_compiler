# Research: sources/llvm-project/mlir/lib/Tools/lsp-server-support/SourceMgrUtils.cpp

## Purpose
This file implements shared source-manager utilities for MLIR LSP servers, including token-to-range conversion, documentation comment extraction, source range containment, and include-file discovery.

## Important APIs/data structures
`convertTokenLocToRange(SMLoc loc, StringRef identifierChars)` expands a source location into an `SMRange` for either a string token or identifier-like token. `extractSourceDocComment(SourceMgr &, SMLoc)` scans preceding `//` lines and returns joined documentation text. `contains(SMRange, SMLoc)` checks pointer containment.

`SourceMgrInclude` represents an include target URI and LSP range. Its `buildHover()` produces a hover containing the included filename and full path. `gatherIncludeFiles(SourceMgr &, SmallVectorImpl<SourceMgrInclude> &)` collects files included directly by the main source buffer.

## Control Flow
String range lexing starts after the opening quote and advances through valid characters and supported escapes until a terminator or invalid escape. Identifier range lexing advances through alnum, underscore, and caller-provided extra characters.

Doc-comment extraction finds the buffer containing a location, drops the current line, then walks upward through adjacent `//` lines. Include gathering walks non-main source buffers, filters for buffers whose include location is in the main file, normalizes the buffer path, converts it to a URI, reconstructs the quoted include range, and appends `SourceMgrInclude`.

## Dependencies
The file depends on `mlir/Tools/lsp-server-support/SourceMgrUtils.h`, LLVM source manager APIs, LLVM LSP `Range`, `Hover`, and `URIForFile`, plus path normalization utilities.

## Integration Points
MLIR, PDLL, and related LSP servers can use these helpers for go-to/include hover behavior, diagnostics ranges, documentation hover content, and source token highlighting.

## Risks
Most logic is pointer-based and assumes locations belong to stable memory buffers. Include range reconstruction scans backward to a quote and assumes expected include syntax. Doc-comment extraction is intentionally heuristic and only handles contiguous preceding line comments.

## Test/build signals
Useful tests cover string escapes, invalid escapes, identifier characters, missing buffers, contiguous and non-contiguous doc comments, include hovers, path normalization, and direct-vs-transitive include filtering. Build signal is `MLIRLspServerSupportLib`.
