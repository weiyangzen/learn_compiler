# Research: sources/llvm-project/mlir/lib/Transforms/OpStats.cpp

## Purpose

`OpStats.cpp` implements the `PrintOpStatsPass`, a diagnostic/statistics pass that walks the current operation subtree and counts occurrences of each MLIR operation name. It can print either a human-readable aligned table or a simple JSON object.

## Important APIs/Data Structures

- `impl::PrintOpStatsPassBase<PrintOpStatsPass>` provides the generated pass base and pass options, including `printAsJSON`.
- `llvm::StringMap<int64_t> opCount` stores operation-name counts keyed by `OperationName::getStringRef()`.
- `raw_ostream *os` is the output sink, defaulting to `llvm::errs()` but overridable by factory constructors.
- `createPrintOpStatsPass(raw_ostream &os)` and `createPrintOpStatsPass(raw_ostream &os, bool printAsJSON)` are the public construction hooks in this file.

## Control Flow

`runOnOperation()` clears prior state, walks `getOperation()` recursively, increments the operation count for every visited operation, then dispatches to `printSummaryInJSON()` or `printSummary()`. The text summary sorts operation names, splits dialect prefixes at the first `.`, computes maximum widths, and prints dialect-aligned rows. The JSON summary sorts keys and emits comma-separated `"op" : count` entries.

## Dependencies

The file depends on MLIR pass declarations and operation walking from `mlir/Transforms/Passes.h`, `mlir/IR/Operation.h`, and `mlir/IR/OperationSupport.h`. Formatting and output are handled by LLVM support utilities: `llvm::sort`, `llvm::right_justify`, `llvm::left_justify`, `llvm::format` support headers, and `raw_ostream`.

## Integration Points

The pass is registered through the generated `GEN_PASS_DEF_PRINTOPSTATSPASS` pass base. The factory functions expose stream-controlled construction for tooling that wants stats routed somewhere other than the default diagnostics stream. The pass marks all analyses preserved because it only reads the IR.

## Risks

The JSON printer manually escapes nothing in operation names; this is acceptable for normal MLIR operation names but would be fragile if operation names could contain JSON-special characters. The table printer assumes operation names split cleanly by dialect prefix and only aligns for readability, not for a stable machine format. Counts include the root operation itself because the pass walks from `getOperation()`.

## Test/Build Signals

Build coverage should verify that the generated pass declarations match `PrintOpStatsPassBase`. Behavioral tests should check sorted output, dialect/no-dialect alignment, JSON comma placement, and that `markAllAnalysesPreserved()` is valid because the pass performs no mutation.
