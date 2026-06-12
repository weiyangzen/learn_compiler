# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/affine.js

## Purpose
This module contributes affine dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `affine_dialect`, a `prec.right(choice(...))` rule. The rule recognizes affine apply, loops, ifs, parallel, min/max, load/store, vector load/store, DMA, prefetch, and yield operations with named fields such as `iv`, `lowerBound`, `upperBound`, `body`, and `attributes`.

## Control Flow
The parent grammar's `custom_operation` can choose `$.affine_dialect`. Tree-sitter then matches one of the affine operation sequences using common helpers for attributes, regions, affine maps, bounds, type annotations, and value-use lists.

## Dependencies
Depends on shared rules from `grammar.js`, including `attribute`, `region`, `_bound`, `_dim_and_symbol_use_list`, `_multi_dim_affine_expr_sq`, and `_type_annotation`.

## Integration Points
Required by `grammar.js` through `require('./dialect/affine')` and merged into the final rule set with `Object.assign`.

## Risks
The operation spelling `affine.delinearlize_index` appears misspelled compared with the comment `affine.delinearize_index`, which may prevent parsing the intended op. Dialect coverage is partial and may lag MLIR syntax changes.

## Test/Build Signals
`test/corpus/affine.txt` exercises affine maps, sets, min/max, DMA, loops, and affine expressions. `npm test` runs `tree-sitter test` against the corpus.
