# Research: sources/llvm-project/mlir/test/lib/Tools/PDLL/TestPDLL.cpp

## Purpose
Provides a test pass for generated PDLL rewrite patterns.

## Important APIs/Data Structures
`TestPDLLPass` freezes a generated `RewritePatternSet` populated by `populateGeneratedPDLLPatterns` from `TestPDLLPatterns.h.inc`.
Local definitions observed: `TestPDLLPass`.

## Control Flow
During pass initialization it compiles/populates patterns once; each run applies the frozen set greedily to the current operation.

## Dependencies
Uses generated PDLL headers, PDL and PDLInterp dialects, the test dialect, cast interfaces, and greedy rewrite infrastructure.
Includes/imports observed: `TestDialect.h`; `TestOps.h`; `mlir/Dialect/PDL/IR/PDL.h`; `mlir/Dialect/PDLInterp/IR/PDLInterp.h`; `mlir/Interfaces/CastInterfaces.h`; `mlir/Parser/Parser.h`; `mlir/Pass/Pass.h`; `mlir/Pass/PassManager.h`; ....

## Integration Points
Registered by `registerTestPDLLPasses` as `test-pdll-pass` and built by `MLIRTestPDLL` with the generated `MLIRTestPDLLPatternsIncGen` target.

## Risks
Pattern staleness or missing generated include dependencies will break build or make the pass no-op; errors may surface only when PDLL tests are enabled.

## Test/Build Signals
CMake generation of `TestPDLLPatterns.h.inc` and lit PDLL/MLIR tests that invoke `test-pdll-pass` are the primary validation signals.

Source length: 54 lines.
