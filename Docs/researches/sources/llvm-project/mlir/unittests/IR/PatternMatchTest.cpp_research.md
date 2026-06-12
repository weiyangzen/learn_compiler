# Research: sources/llvm-project/mlir/unittests/IR/PatternMatchTest.cpp

## Purpose
This file tests that rewrite patterns correctly record generated operation names and benefits.

## Important APIs/Data Structures
The file defines `AnOpRewritePattern` deriving from `OpRewritePattern<test::OpA>`. It uses `RewritePatternSet`, native function patterns, `PatternRewriter`, `PatternBenefit`, and generated operation-name metadata.

## Control Flow
One test constructs the custom pattern and checks `getGeneratedOps()` contains `test::OpB`. Another adds a function-based pattern to `RewritePatternSet` with benefit `3` and generated name metadata, then checks the stored native pattern fields.

## Dependencies
Dependencies include pattern match support, generated test dialect ops, and gtest.

## Integration Points
The tests validate metadata consumed by pattern drivers and conversion infrastructure when reasoning about generated operations.

## Risks
The `matchAndRewrite` bodies always fail; the file only tests pattern metadata, not rewrite application.

## Test/Build Signals
Passing tests signal that both class-based and function-based rewrite pattern construction preserve generated-op name lists and benefit values.
