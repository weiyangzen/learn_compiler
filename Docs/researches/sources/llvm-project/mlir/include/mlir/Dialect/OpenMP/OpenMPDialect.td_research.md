# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPDialect.td

## Purpose

`OpenMPDialect.td` declares the MLIR OpenMP dialect metadata used by TableGen to generate dialect classes, parser/printer behavior, and namespace information.

## Important APIs and Data Structures

- `OpenMP_Dialect` has dialect name `omp`.
- The C++ namespace is `::mlir::omp`.
- Dependent dialects are LLVM and func dialects.
- `useDefaultAttributePrinterParser` and `useDefaultTypePrinterParser` are enabled.

## Control Flow

This file is declarative. During TableGen generation, the dialect definition produces generated declarations and definitions included by OpenMP C++ headers. At runtime, dialect registration loads the declared dependent dialects and uses default attribute/type parsing where generated attribute/type definitions support it.

## Dependencies

It includes `mlir/IR/DialectBase.td`. The dependent dialect list references `::mlir::LLVM::LLVMDialect` and `::mlir::func::FuncDialect`.

## Integration Points

Other OpenMP TableGen files include this dialect definition to bind attributes, types, and operations to `omp`. The generated dialect declarations are included by `OpenMPDialect.h` and compiled into the OpenMP dialect library.

## Risks

Changing the dialect name or namespace would break textual IR compatibility and C++ API names. Dependent dialect declarations must remain accurate for operations and types that require LLVM or func dialect constructs.

## Test and Build Signals

Build signals include generation of `OpenMPOpsDialect.h.inc` and `.cpp.inc`. Test signals include `omp` dialect registration, parsing OpenMP textual IR, printing OpenMP attributes/types, and loading dependent dialects as expected.
