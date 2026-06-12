# Research: sources/llvm-project/mlir/test/CAPI/ir.c

## Purpose
This large C API test exercises core MLIR IR construction, traversal, printing, type/attribute creation, affine utilities, dialect registration, operands/uses, cloning, diagnostics, symbol tables, walking, threading, locations, block predecessors/successors, and interface queries.

## Important APIs/Data Structures
Important local structures include `ResourceDeleteUserData`, `OpListNode`, `ModuleStats`, diagnostic user-data records, and walk callback data. The test uses a broad set of C APIs from `mlir-c/IR.h`, builtin attributes/types, affine expressions/maps, integer sets, diagnostics, Func dialect, interfaces, support utilities, and register-everything.

## Control Flow
The test starts by constructing an `add` module with explicit operation states, regions, blocks, attributes, and operands. It traverses that IR to collect operation/value/block/region statistics, then checks printing flags and attribute mutation. Later sections create insertion-order examples, infer result types, print builtin types and attributes, exercise dense/sparse/resource attributes, build affine maps and integer sets, test dialect loading and operation registration, inspect backreferences, mutate operands and uses, clone operations, capture diagnostics, manipulate symbol tables, walk operations, create thread pools, validate locations and diagnostics, inspect block CFG links, and query operation interfaces. `main` loads selected dialects, runs the sections, and returns accumulated failure state.

## Dependencies
The file depends on MLIR C IR, affine, builtin attributes/types, diagnostics, Func dialect, interfaces, register-everything, support headers, and standard C libraries.

## Integration Points
It is built as `mlir-capi-ir-test` from `test/CAPI/CMakeLists.txt`. Its printed output is the canonical FileCheck-based regression surface for many low-level C APIs.

## Risks
Because the file covers many APIs, output ordering and exact printer format changes can cause broad FileCheck churn. Manual memory management is pervasive: operations, modules, contexts, blocks, resources, printing flags, and diagnostic handlers must be destroyed or detached correctly.

## Test/Build Signals
The RUN line is `mlir-capi-ir-test 2>&1 | FileCheck %s`. Numerous `CHECK-LABEL` blocks, including `@stats`, `@types`, `@attrs`, affine sections, registration, operands, clone, symbol table, operation walk, location, diagnostics, block predecessor/successor, and interfaces, are the main validation signals.
