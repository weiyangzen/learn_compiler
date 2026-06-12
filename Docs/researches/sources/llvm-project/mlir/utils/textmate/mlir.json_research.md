# Research: sources/llvm-project/mlir/utils/textmate/mlir.json

## Purpose
This TextMate grammar provides MLIR syntax highlighting for editors that consume `.tmLanguage.json`-style grammars.

## Important APIs/Data Structures
The root declares name `MLIR`, file type `mlir`, and repository rules for comments, numbers, strings, top-level entities, alias definitions, operations, regions/attribute dictionaries, attributes, SSA values, blocks, types, and identifiers.

## Control Flow
TextMate pattern evaluation starts with comment, string, and top-level entity includes. Repository patterns recursively include operation bodies, attribute values, nested dictionaries, and type/attribute forms using `begin`/`end`, `match`, and capture scopes.

## Dependencies
No code dependencies; consumers are TextMate-compatible editors or tooling. The grammar depends on regex behavior supported by those consumers.

## Integration Points
Used by editor integrations for `.mlir` files. It overlaps in purpose with the Pygments lexer and tree-sitter grammar but targets a different highlighting ecosystem.

## Risks
Regex-based region detection distinguishes operation regions from attribute dictionaries heuristically and can mis-scope complex MLIR. Alias patterns use `\w`, which is narrower than the full MLIR identifier grammar.

## Test/Build Signals
Editor smoke tests should inspect highlighting for aliases, generic/custom operations, nested attributes, strings, numbers, SSA values, and block labels.
