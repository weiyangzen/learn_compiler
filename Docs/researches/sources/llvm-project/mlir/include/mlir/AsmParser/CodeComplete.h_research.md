# Research: sources/llvm-project/mlir/include/mlir/AsmParser/CodeComplete.h

## Purpose
This header declares the abstract parser callback interface used to surface code-completion events from MLIR assembly parsing to language tooling.

## Important APIs/Data Structures
`AsmParserCodeCompleteContext` stores the source location of the completion request and exposes `getCodeCompleteLoc`. Derived classes must implement hooks for dialect names, operation names, SSA value completions, block completions, expected token completions, attributes, dialect attributes or aliases, types, and dialect types or aliases.

The completion hooks receive prefixes, dialect names, alias maps, type strings, or optional-token metadata depending on parser context.

## Control Flow
A tooling client constructs a derived context with the requested `SMLoc` and passes it to `parseAsmSourceFile`. As the parser reaches completion points, it calls the appropriate virtual hook. The default `completeDialectName()` overload delegates to `completeDialectName("")`.

## Dependencies
The header includes `mlir/Support/LLVM.h`, `llvm/ADT/StringMap.h`, and `llvm/Support/SourceMgr.h`. It uses MLIR `Attribute`, `Type`, LLVM `StringRef`, `ArrayRef`, `StringMap`, `SMLoc`, and `std::string`.

## Integration Points
This interface is for MLIR LSP/editor integration rather than general compiler clients. It pairs with the assembly parser and can use parser alias maps to offer context-aware attribute/type completions.

## Risks
All hooks are pure virtual, so derived classes must implement the full surface. Completion is parser-position-sensitive; clients must be prepared for partial or invalid IR. Alias maps reference parser state and should not be retained beyond the callback unless copied.

## Test/Build Signals
Tests should provide a fake completion context and verify callbacks for dialects, operations, SSA values, blocks, expected tokens, attribute aliases, dialect attributes, type aliases, and dialect types at representative parse positions.
