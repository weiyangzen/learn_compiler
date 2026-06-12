# Research: sources/llvm-project/mlir/include/mlir/Tools/lsp-server-support/SourceMgrUtils.h

## Purpose

`SourceMgrUtils.h` declares utility functions for connecting LLVM `SourceMgr` data to LSP ranges, hover information, documentation comments, and include listings.

## Important APIs and Data Structures

- `convertTokenLocToRange(SMLoc, StringRef identifierChars)` heuristically builds a token `SMRange`.
- `extractSourceDocComment(SourceMgr &, SMLoc)` returns optional documentation text.
- `contains(SMRange, SMLoc)` checks inclusive containment.
- `SourceMgrInclude` stores included file URI and directive range and can `buildHover`.
- `gatherIncludeFiles(SourceMgr &, SmallVectorImpl<SourceMgrInclude> &)` collects processed include buffers.

## Control Flow

LSP code parses source through `SourceMgr`, then converts source locations to protocol ranges for diagnostics, hovers, and completion. Include buffers in the source manager are gathered and converted to URI/range records for editor features.

## Dependencies

The header depends on MLIR support aliases, LLVM LSP protocol types, LLVM `SourceMgr`, and optional strings.

## Integration Points

It supports MLIR, PDLL, and TableGen LSP servers. Parser/code-completion callbacks provide `SMLoc` values that these utilities translate into LSP-facing positions and ranges.

## Risks

Token range computation is heuristic and may be wrong for unusual lexical forms. `contains` intentionally differs from `SMRange` by including the end location. Include gathering assumes non-main buffers are includes, which may not hold if a source manager is used differently.

## Test and Build Signals

Signals include LSP range conversion tests, hover output tests for includes, documentation comment extraction tests, and editor integration tests showing accurate diagnostics and include navigation.
