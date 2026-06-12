# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/scf.js

## Purpose
This module defines tree-sitter grammar rules for MLIR structured control-flow operations.

## Important APIs/Data Structures
Exports `scf_dialect` and `scf_case_label`. It covers condition, execute_region, if, index_switch, for, forall, forall.in_parallel, parallel, reduce, reduce.return, while, and yield.

## Control Flow
Rules parse control-flow keywords, loop bounds, iter args, shared outs, regions, optional returns, and optional attributes. Case labels parse either `case <integer>` or `default`.

## Dependencies
Uses common grammar rules for value uses/lists, assignment lists, regions, type/function annotations, attributes, and function returns.

## Integration Points
Imported by `grammar.js`; many MLIR examples rely on SCF regions and loop syntax.

## Risks
SCF syntax is rich, and this grammar models a subset of custom forms. `scf.index_switch` case structure is simplified and may not match full assembly grammar.

## Test/Build Signals
Tests should include if/else, for, forall, parallel, while, reduce, yield, and index_switch examples.
