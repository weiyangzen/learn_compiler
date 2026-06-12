# Research: sources/llvm-project/mlir/lib/Dialect/SMT/CMakeLists.txt

## Purpose

This CMake file adds the SMT dialect IR subdirectory. It is the top-level build entry for the MLIR SMT dialect implementation area.

## Important APIs/data structures

- `add_subdirectory(IR)` delegates actual SMT dialect library construction to `lib/Dialect/SMT/IR/CMakeLists.txt`.

## Control Flow

During CMake configuration, this file enters the `IR` subdirectory so the dialect library, generated headers, and dependencies are declared there.

## Dependencies

The direct file has no library dependencies of its own. It depends structurally on the `IR` directory existing and containing the SMT dialect build rules.

## Integration Points

This is the integration point that makes the SMT dialect IR build reachable from the broader MLIR dialect build tree. Without it, the nested `MLIRSMT` target would not be added by this path.

## Risks

Because the file is intentionally minimal, the main risk is accidental removal or renaming of the `IR` subdirectory entry, which would silently disconnect SMT dialect implementation from aggregate dialect builds.

## Test/build signals

The relevant signal is that CMake descends into `mlir/lib/Dialect/SMT/IR` and creates the `MLIRSMT` target. A full MLIR build that references SMT headers or operations should configure and link successfully.
