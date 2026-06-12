# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/Transforms/DIExpressionLegalization.cpp

## Purpose
This file defines debug-info expression legalization for LLVM dialect attributes. Its current concrete rewrite merges adjacent `DW_OP_LLVM_fragment` operators so exported LLVM debug metadata has a normalized fragment expression.

## Important APIs/data structures
`MergeFragments` is an expression rewrite pattern with `match` and `replace` methods. It works on `DIExpressionAttr` operator ranges and creates replacement `OperatorT` values. `legalizeDIExpressionsRecursively(Operation *)` constructs a `DIExpressionRewriter`, registers `MergeFragments`, and applies it through `AttrTypeReplacer`.

## Control Flow
`MergeFragments::match` succeeds only when the first two unprocessed operators are both `DW_OP_LLVM_fragment`. `replace` adds the two fragment offsets and preserves the size from the first fragment, creating a single replacement fragment. The recursive legalization function installs a replacement callback for every `LLVM::DIExpressionAttr` found beneath an operation and rewrites each expression with the registered pattern.

## Dependencies
The file depends on `DIExpressionLegalization.h`, `DIExpressionRewriter`, MLIR attribute/type replacement infrastructure through that header, and LLVM DWARF opcode constants from `llvm/BinaryFormat/Dwarf.h`.

## Integration Points
`LegalizeForExport.cpp` invokes `legalizeDIExpressionsRecursively` as part of LLVM dialect export preparation. Any pass or translation path that needs normalized debug expressions can call the same utility.

## Risks
The merge rule is specific to adjacent fragments at the front of the current rewrite window; correctness depends on the rewriter repeatedly feeding replacements back into the input deque. Fragment semantics are subtle, and preserving the first size while adding offsets assumes the earlier operator is closer to the IR value. There is no explicit rewrite limit in this call, so patterns must be terminating.

## Test/build signals
Tests should cover expressions with two and more consecutive fragments, non-fragment operators, and recursive replacement inside operation attributes and locations where DI expressions appear. Build coverage comes through `MLIRLLVMIRTransforms`.
