# Research: sources/llvm-project/mlir/test/lib/Analysis/TestSlice.cpp

## Purpose

Implements `test-print-topological-sort`, a pass that exercises topological-sort utilities over operations marked for sorting inside a symbol operation.

## Important APIs and Data Structures

Uses `TopologicalSortUtils`, builtin integer types, `SymbolOpInterface`, and pass infrastructure. The important marker attributes are `test_to_sort` on operations to include and `test_sort_index` on sorted operations.

## Control Flow

The pass walks the current symbol operation, collects operations with unit attribute `test_to_sort` into a deterministic set, calls `topologicalSort`, and writes an i32 `test_sort_index` attribute on each sorted operation according to the computed order.

## Dependencies

Depends on MLIR analysis utilities for topological sorting, builtin integer type/attribute construction, symbol interface pass support, and the pass manager.

## Integration Points

Built into `MLIRTestAnalysis`; provides regression coverage for topological ordering of selected operations in symbol-scoped test IR.

## Risks

Selection attributes and operation ordering are test-visible. If the topological utility changes tie-breaking or dependency treatment, the assigned `test_sort_index` values can change.

## Test and Build Signals

Build success plus FileCheck over `test_sort_index` attributes after invoking `test-print-topological-sort`.
