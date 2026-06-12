# Research: sources/llvm-project/mlir/unittests/Transforms/Canonicalizer.cpp

## Purpose
`Canonicalizer.cpp` tests that canonicalizer pattern disabling can suppress selected patterns while allowing others to run.

## Important APIs and Data Structures
`RewritePattern`, `PatternRewriter`, `GreedyRewriteConfig`/canonicalizer pass controls, `PassManager`, `parseSourceString`, and custom test dialect operation registration.

## Control Flow
The file defines enabled and disabled patterns over a test dialect, parses IR, configures canonicalization with disabled pattern labels or debug names, runs the pass manager, and checks that only the enabled rewrite effect appears.

## Dependencies
Depends on MLIR pattern matching, parser, pass manager, greedy pattern rewrite driver, transform passes, and GoogleTest.

## Integration Points
Pattern disabling is used by debugging, reduction, and selective canonicalization workflows.

## Risks
Pattern labels/debug names must match the canonicalizer's filtering logic. If disabled patterns still run, tests and users cannot isolate problematic rewrites.

## Test and Build Signals
`CanonicalizerTest.TestDisablePatterns` passing confirms pattern filtering works in the canonicalizer pipeline.
