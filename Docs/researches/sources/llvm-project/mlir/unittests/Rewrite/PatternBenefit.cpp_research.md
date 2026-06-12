# Research: sources/llvm-project/mlir/unittests/Rewrite/PatternBenefit.cpp

## Purpose
`PatternBenefit.cpp` verifies that `PatternApplicator` processes rewrite patterns in descending benefit order.

## Important APIs and Data Structures
`RewritePattern`, `PatternBenefit`, `PatternApplicator`, `OwningOpRef`, and GoogleTest assertions.

## Control Flow
The file defines two simple patterns with distinct benefits, inserts them into an applicator, registers a callback that records visitation order, and verifies the higher-benefit pattern is visited before the lower-benefit one.

## Dependencies
Depends on MLIR pattern matching, rewrite applicator support, owning op references, and GoogleTest.

## Integration Points
Pattern benefit ordering affects greedy rewrites, canonicalization, and conversion pattern application.

## Risks
Wrong ordering can change optimization results or make lower-quality patterns preempt more specific ones. Equal-benefit stability is not the focus here.

## Test and Build Signals
`PatternBenefitTest.BenefitOrder` passing confirms basic priority ordering.
