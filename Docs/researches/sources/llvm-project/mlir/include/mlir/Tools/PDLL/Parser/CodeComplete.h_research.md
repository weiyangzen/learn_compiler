# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/Parser/CodeComplete.h

## Purpose

`CodeComplete.h` declares the parser callback interface for PDLL code completion and signature help.

## Important APIs and Data Structures

- `CodeCompleteContext` stores the requested completion `SMLoc`.
- Completion hooks cover tuple member access, operation member access, operation attribute names, constraint names, dialect names, operation names, pattern metadata, and include filenames.
- Signature hooks cover callable calls and operation operand/result lists.
- Most hooks default to no-op; selected hooks have non-trivial virtual defaults implemented elsewhere.

## Control Flow

The parser checks the configured completion location while parsing. When the parse reaches a relevant syntactic/semantic context, it calls the corresponding hook with the best available AST type, scope, dialect, operation name, or argument count. Completion generally causes `parsePDLLAST` to return failure after signaling suggestions.

## Dependencies

The header depends on MLIR support aliases, LLVM `SourceMgr` location types, optional values, and forward declarations of PDLL AST declarations/types.

## Integration Points

`Parser.h` accepts an optional `CodeCompleteContext *`. PDLL LSP server implementations subclass this interface to translate parser events into LSP completions and signature help.

## Risks

Hooks may be called with partial or unknown semantic state, such as missing operation names or null scopes. Implementations must tolerate invalid source ranges and avoid assuming parse success after a completion callback.

## Test and Build Signals

Signals include LSP completion tests for tuple members, operation members, constraints, dialects, includes, and call signatures; parser tests ensuring completion stops cleanly; and builds of PDLL tooling with custom completion subclasses.
