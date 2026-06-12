# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/grammar.js

## Purpose
This is the root tree-sitter grammar for MLIR. It defines common MLIR syntax and combines dialect-specific operation modules into a parser named `mlir`.

## Important APIs/Data Structures
The `common` object contains top-level, literal, identifier, operation, block, region, type, attribute, affine expression, function, list, and dialect-attribute rules. It imports dialect modules for builtin, func, LLVM, arith, math, cf, scf, memref, vector, tensor, bufferization, affine, and linalg.

## Control Flow
`module.exports = grammar(...)` sets extras, conflict declarations, and merges common plus dialect rule objects. Parsing starts at `toplevel`, where entries are operations or alias definitions. `operation` dispatches to generic or custom operation forms, and `custom_operation` chooses among imported dialect rules.

## Dependencies
Requires Node/CommonJS and the tree-sitter grammar DSL. Depends on all local `dialect/*.js` modules.

## Integration Points
Referenced as `main` in `package.json` and consumed by `tree-sitter generate` and `tree-sitter test`. Dialect modules rely on its shared helper rules.

## Risks
The grammar is hand-written and partial. Some literals and string escaping are simplified. Conflicts are manually declared. Dialect-specific custom operations can diverge from MLIR's evolving assembly formats.

## Test/Build Signals
`npm run compile` runs `tree-sitter generate`; `npm test` runs the corpus. Parser changes should add or update corpus files.
