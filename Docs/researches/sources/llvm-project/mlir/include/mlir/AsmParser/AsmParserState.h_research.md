# Research: sources/llvm-project/mlir/include/mlir/AsmParser/AsmParserState.h

## Purpose
This header declares `AsmParserState`, a tooling-oriented data structure that records source-manager ranges for entities parsed from textual MLIR. It is intended for language tooling and analysis over text, not normal compilation.

## Important APIs/Data Structures
`SMDefinition` stores a definition `SMRange` and use ranges. `OperationDefinition` stores an `Operation *`, operation-name range, full operation scope range, result group definitions, and symbol uses. `BlockDefinition` stores a `Block *`, block-name definition/use information, and argument definitions.

`AttributeAliasDefinition` and `TypeAliasDefinition` store alias names, definitions/uses, and resolved `Attribute` or `Type` values.

Iterator aliases expose pointee iterators over stored block, operation, attribute alias, and type alias definitions. Lookup APIs include `getBlockDefs`, `getBlockDef`, `getOpDefs`, `getOpDef`, `getAttributeAliasDefs`, `getAttributeAliasDef`, `getTypeAliasDefs`, and `getTypeAliasDef`.

Population APIs include `initialize`, `finalize`, `startOperationDefinition`, `finalizeOperationDefinition`, region start/finalize hooks, definition addition for blocks and block arguments, alias definition addition, value/block/alias/symbol use recording, and `refineDefinition` for placeholder value replacement.

## Control Flow
The parser calls `initialize` before recording state under a top-level operation. As it recognizes operations and nested regions, it brackets them with start/finalize calls, records definitions as entities are introduced, and records uses when references are parsed. `finalizeOperationDefinition` connects the most recently started operation definition to the concrete `Operation *`, name/source range, end location, and result groups.

After parsing, `finalize` completes in-progress state. Tooling then queries the ranges and use lists. `convertIdLocToRange` provides a heuristic source range for an identifier starting at a given `SMLoc`.

## Dependencies
The header includes `mlir/IR/Attributes.h`, `mlir/IR/Types.h`, `llvm/Support/SMLoc.h`, and `<cstddef>`. It uses MLIR `Operation`, `OperationName`, `Block`, `BlockArgument`, `Value`, `SymbolRefAttr`, `Attribute`, `Type`, `SMRange`, `SMLoc`, `StringRef`, `SmallVector`, `ArrayRef`, `iterator_range`, and `std::unique_ptr`.

## Integration Points
`parseAsmSourceFile` can populate an `AsmParserState`. MLIR language servers, editors, source navigation tools, and diagnostic enrichers can use it to map SSA values, blocks, symbols, operations, and aliases back to textual ranges.

## Risks
Stored raw `Operation *` and `Block *` references are only meaningful while the parsed IR remains valid. The state is populated through parser-internal sequencing, so missing finalize calls or mismatched region/operation nesting would corrupt source mappings. Symbol reference use locations must match nested reference counts one-to-one.

## Test/Build Signals
Tests should cover source locations for operations, result groups, blocks, block arguments, aliases, nested symbols, region scopes, placeholder value refinement, identifier range conversion, move assignment, and behavior when queried entities have no definition.
