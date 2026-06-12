# Research: sources/llvm-project/polly/include/polly/JSONExporter.h

## Purpose

`JSONExporter.h` declares import and export entry points for Polly's `.jscop` files. These files externalize SCoP descriptions and schedules so users or tools can inspect or modify them.

## Important APIs and Data Structures

- `void runImportJSON(Scop &S, DependenceAnalysis::Result &DA)` imports a SCoP from a JSON file whose name is derived from the function and SCoP name.
- `void runExportJSON(Scop &S)` exports the SCoP to a similarly named JSON file.
- The import path receives `DependenceAnalysis::Result`, indicating imported schedules/accesses need dependence-aware validation or invalidation.

## Control Flow

Export serializes the current SCoP model to a `.jscop` file. Import reads an external `.jscop`, applies changes to the in-memory `Scop`, and interacts with dependence analysis to preserve correctness. The phase manager has `ImportJScop` before optimization and `ExportJScop` after optimization.

## Dependencies

This header includes `polly/DependenceInfo.h`, which supplies the dependence-analysis result type and also forward-declares `Scop`. Implementation will depend on file I/O and the full SCoP model.

## Integration Points

The interface is used by manual tuning workflows and regression tests that compare or inject schedules. It touches `Scop` schedules, access relations, and dependence validity.

## Risks

External JSON can describe schedules or access changes that violate dependences. Import must validate or reject unsafe changes and ensure cached analyses are updated. File naming derived from function/SCoP names is convenient but can create collisions or fragile tests if names change.

## Test and Build Signals

Tests should cover round-trip export/import, invalid imported schedules, and naming behavior. Build signals include breakage when `DependenceAnalysis::Result` or `Scop` mutation APIs change.
