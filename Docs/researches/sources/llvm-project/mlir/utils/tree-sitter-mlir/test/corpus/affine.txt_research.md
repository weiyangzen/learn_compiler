# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/test/corpus/affine.txt

## Purpose
This tree-sitter corpus file tests parsing of affine maps, affine sets, and affine dialect operations.

## Important APIs/Data Structures
The file contains standard tree-sitter corpus sections separated by `====` and `----`. Test cases include affine map indexing/sums, affine set expressions, `affine.min`/`affine.max`, DMA start/wait with complex expressions, and complex affine expressions. Expected parse trees are written as S-expressions.

## Control Flow
`tree-sitter test` reads each corpus section, parses the MLIR input above the separator, and compares the generated syntax tree with the expected tree below it.

## Dependencies
Depends on the grammar defined by `grammar.js` and the affine/common dialect rules. Also exercises func, memref, and arith rules used inside affine examples.

## Integration Points
Provides regression coverage for `dialect/affine.js` and shared affine expression parsing in `grammar.js`.

## Risks
Expected trees can become stale when grammar node names or field structures change. Because the corpus is affine-focused, it may not cover every affine op modeled in the grammar.

## Test/Build Signals
The direct signal is `npm test` or `tree-sitter test` passing in `utils/tree-sitter-mlir`. Updating expected trees should be done intentionally with review.
