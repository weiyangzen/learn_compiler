# Research: sources/llvm-project/mlir/tools/mlir-tblgen/mlir-tblgen.cpp

## Purpose
This is the top-level executable entry for MLIR's `mlir-tblgen` tool. It delegates command-line processing and backend dispatch to `MlirTblgenMain` and registers a simple `print-records` backend.

## Important APIs/Data Structures
The file uses `mlir::GenRegistration` to register `print-records`. That backend receives a `RecordKeeper` and writes all records to the output stream.

## Control Flow
Static initialization registers `print-records`. `main` calls `MlirTblgenMain(argc, argv)`, which discovers and runs registered generators.

## Dependencies
Dependencies are intentionally minimal: `mlir/TableGen/GenInfo.h`, `mlir/Tools/mlir-tblgen/MlirTblgenMain.h`, and LLVM `RecordKeeper`.

## Integration Points
All generator files linked into the `mlir-tblgen` binary register actions through the same `GenRegistration` mechanism. This file supplies the process entry point that exposes them to users and build rules.

## Risks
The tool relies on static registration from linked translation units. Missing object files or link changes can silently remove generator actions. `print-records` emits raw TableGen records and is useful for debugging but not a structured API.

## Test/Build Signals
Successful construction of `mlir-tblgen` and being able to run `mlir-tblgen -print-records` are direct signals. Other backend tests indirectly validate that `MlirTblgenMain` reaches linked registrations.
