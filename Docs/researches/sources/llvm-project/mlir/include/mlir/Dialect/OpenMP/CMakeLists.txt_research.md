# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/CMakeLists.txt

## Purpose

This CMake file configures TableGen generation for the MLIR OpenMP dialect. It builds generated directive metadata, dialect declarations, operation declarations/definitions, clause operand helpers, types, enums, attributes, documentation, operation interfaces, and type interfaces.

## Important APIs and Data Structures

- `add_subdirectory(Transforms)` includes OpenMP transform pass generation.
- `mlir_tablegen(OmpCommon.td --gen-directive-decl --directives-dialect=OpenMP)` imports OpenMP directive metadata from LLVM frontend TableGen definitions.
- `mlir_tablegen(no-output -verify-openmp-ops)` runs the OpenMP verifier TableGen backend as a build-time check.
- Generated outputs include `OpenMPOpsDialect.*.inc`, `OpenMPOps.*.inc`, `OpenMPClauseOps.h.inc`, `OpenMPOpsTypes.*.inc`, `OpenMPOpsEnums.*.inc`, `OpenMPOpsAttributes.*.inc`, `OpenMPOpsInterfaces.*.inc`, and `OpenMPTypeInterfaces.*.inc`.
- Targets include `omp_common_td`, `MLIROpenMPOpsIncGen`, and `MLIROpenMPTypeInterfacesIncGen`.

## Control Flow

CMake first descends into transform pass definitions, then switches TableGen input to LLVM's `OMP.td` to generate shared directive declarations. It then switches to `OpenMPOps.td` to verify and generate dialect, operation, clause, type, enum, attribute, and documentation artifacts. Finally it switches to `OpenMPTypeInterfaces.td` for type-interface generation.

## Dependencies

The file depends on MLIR CMake TableGen helper macros, LLVM frontend `OMP.td`, local `OpenMPOps.td`, and local `OpenMPTypeInterfaces.td`. Generated documentation depends on the dialect doc generation machinery.

## Integration Points

Generated outputs are included by `OpenMPDialect.h`, `OpenMPClauseOperands.h`, `OpenMPInterfaces.h`, and other OpenMP dialect implementation files. The explicit dependency from `OpenMPDialectDocGen` to `omp_common_td` ensures documentation generation sees common directive declarations.

## Risks

Incorrect `LLVM_TARGET_DEFINITIONS` ordering can generate files from the wrong `.td` input. The `no-output` verifier target is intentionally non-code-generating but enforces OpenMP op definition consistency, so removing it would weaken build-time validation. Missing generated targets would break headers that include `.inc` files.

## Test and Build Signals

Build signals include successful CMake configuration, successful TableGen generation for all listed `.inc` files, and execution of the OpenMP op verifier backend. Documentation generation for `OpenMPDialect` is another signal that dialect metadata is coherent.
