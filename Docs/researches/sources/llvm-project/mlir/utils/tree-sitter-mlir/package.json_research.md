# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/package.json

## Purpose
This package manifest defines the MLIR tree-sitter grammar package and its development commands.

## Important APIs/Data Structures
The package is named `tree-sitter-mlir`, version `0.0.1`, licensed Apache-2.0, with `grammar.js` as main. Scripts are `compile`, `update-tests`, and `test`. It declares `nan` as a dependency and `glob` plus `tree-sitter-cli` as dev dependencies. The `tree-sitter` metadata maps scope `source.mlir` to `.mlir` files.

## Control Flow
NPM scripts delegate to tree-sitter CLI commands: generate parser code, update corpus outputs, and run tests.

## Dependencies
Requires Node/npm and tree-sitter CLI. Native parser generation may also require platform build tooling depending on tree-sitter workflow.

## Integration Points
Used by developers maintaining the grammar. Editors and package consumers use the tree-sitter metadata to associate MLIR files with this grammar.

## Risks
The package version is early (`0.0.1`), reflecting likely partial coverage. Dependency versions are older and may need compatibility review with current Node/tooling.

## Test/Build Signals
Run `npm ci`, `npm run compile`, and `npm test` from this directory.
