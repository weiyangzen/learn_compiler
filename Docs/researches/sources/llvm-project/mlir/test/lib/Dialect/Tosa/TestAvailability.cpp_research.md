# Research: sources/llvm-project/mlir/test/lib/Dialect/Tosa/TestAvailability.cpp

## Purpose
This file defines a pass that prints TOSA operation profile and extension availability for testing interface queries.

## Important APIs/Data Structures
The pass is `PrintOpAvailability`, an `OperationPass<ModuleOp>`. It queries `tosa::QueryProfileInterface`, `tosa::QueryExtensionInterface`, `tosa::Profile`, and `tosa::Extension`.

## Control Flow
The pass iterates module `func::FuncOp`s, prints each function name, finds the loaded TOSA dialect, walks nested operations, filters to TOSA ops, and prints any reported profile or extension groups.

## Dependencies
It depends on Func dialect ops, TOSA IR interfaces/enums, MLIR pass infrastructure, and LLVM output streams/interleave helpers.

## Integration Points
`registerPrintTosaAvailabilityPass()` registers `test-tosa-op-availability` for test tools.

## Risks
The pass writes directly to `llvm::outs`, so output ordering is part of FileCheck contracts. It assumes the TOSA dialect is loaded; if not, no ops match the dialect pointer.

## Test and Build Signals
Build verifies TOSA query interfaces are available. Lit tests run `test-tosa-op-availability` and check printed profile/extension lists for selected TOSA ops.
