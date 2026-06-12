# Research: sources/llvm-project/mlir/lib/AsmParser/AsmParserState.cpp

## Purpose
`AsmParserState.cpp` implements `mlir::AsmParserState`, a side-channel data collector populated during parsing. It records source ranges for operations, blocks, block arguments, SSA uses, symbol uses, and attribute/type aliases so tools can map parsed IR back to assembly text.

## Important APIs/data structures
- `AsmParserState::Impl` owns vectors of `OperationDefinition`, `BlockDefinition`, `AttributeAliasDefinition`, and `TypeAliasDefinition` plus reverse maps from IR objects or alias names to vector indices.
- `PartialOpDef` tracks in-progress operations and optionally a `SymbolUseMap` when the operation has `OpTrait::SymbolTable`.
- `SymbolUseMap` maps a `SymbolRefAttr` to source ranges for each nested reference segment.
- `placeholderValueUses` stores uses of temporary SSA placeholder values until real definitions are refined.
- `symbolTableOperations`, `symbolUseScopes`, and `SymbolTableCollection` support delayed resolution of symbol references against symbol-table operations.
- Public methods include accessors (`getBlockDefs`, `getOpDefs`, alias lookup), lifecycle hooks (`initialize`, `finalize`, `startOperationDefinition`, `finalizeOperationDefinition`, region hooks), definition/use recording, and `refineDefinition`.

## Control Flow
Parsing calls `initialize` for the top-level operation, then pushes operation/region scopes as syntax is entered. Operation finalization creates an `OperationDefinition`, records result groups, and captures symbol-table use maps when relevant. Block and argument definitions update or complete prior forward-reference entries. Value uses either attach directly to operation result groups or block argument definitions, or are stored as placeholder uses if the operation result is still unresolved. At finalization, `resolveSymbolUses` looks up symbol references in recorded symbol table operations and attaches source-use ranges to target operation definitions.

## Dependencies
The implementation depends on public `mlir/AsmParser/AsmParserState.h`, IR classes (`Operation`, `Value`, `Types`, `Attributes`, `SymbolTable`), and LLVM containers/string helpers. It mirrors lexer string handling with `lexLocStringTok` and uses `SMRange`/`SMLoc` from LLVM source management.

## Integration Points
`Parser.cpp`, `AttributeParser.cpp`, and `DialectSymbolParser.cpp` call these hooks when `ParserState::asmState` is non-null. Symbol references parsed as `SymbolRefAttr` are recorded here. Forward SSA references created by `OperationParser` are later connected through `refineDefinition` when the real value appears.

## Risks
Source range conversion is intentionally lightweight and must stay in sync with lexer identifier/string rules. Type alias use recording asserts that the alias definition exists, while attribute aliases tolerate forward references for locations. Symbol resolution is delayed and best-effort: unresolved symbols are ignored during `resolveSymbolUses`, so diagnostics must come from normal IR verification or symbol-table semantics elsewhere. Placeholder use cleanup relies on the operation parser calling `refineDefinition`.

## Test/build signals
This file is compiled into `MLIRAsmParser`. Useful tests include parser-state source mapping, alias use/definition reporting, symbol-table reference mapping, forward SSA reference refinement, block forward references, and location alias references.
