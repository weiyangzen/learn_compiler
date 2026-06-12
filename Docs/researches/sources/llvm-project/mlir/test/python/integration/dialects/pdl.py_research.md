# Research: sources/llvm-project/mlir/test/python/integration/dialects/pdl.py

## Purpose

`pdl.py` integration-tests Python construction and execution of PDL rewrite patterns, including native Python constraint/rewrite callbacks.

## Important APIs/Data Structures

Important APIs are `pdl.PatternOp`, PDL operation/type/value matching ops, `RewritePatternSet`, `PDLPatternModule`, `apply_patterns_and_fold_greedily`, `register_pdl_rewrite_function`, custom `myint` dialect loading, and arith/func builders.

## Control Flow

The file first defines simple PDL patterns that replace arith add with multiply. It then loads a small custom integer dialect to avoid built-in folding, builds PDL patterns for constant folding and expansion, registers Python rewrite/constraint functions, applies them greedily, and prints transformed modules.

## Dependencies

Dependencies are dialects `arith`, `func`, `pdl`, builtin `module`, `mlir.ir`, and `mlir.rewrite`.

## Integration Points

It verifies that Python-authored PDL modules and Python callback functions can drive MLIR's rewrite engine against payload IR.

## Risks

Callback registration names and PDL operand/result wiring must match exactly. Built-in canonicalization can mask Python-defined folds, which is why the custom `myint` dialect is used. Greedy rewriting can also make output order sensitive.

## Test/Build Signals

FileCheck labels verify arith add-to-mul rewrites, custom constant folding, constraint-driven replacement, and recursive expansion output.
