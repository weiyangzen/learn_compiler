# Research: sources/llvm-project/mlir/tools/mlir-linalg-ods-gen/mlir-linalg-ods-yaml-gen.cpp

## Purpose
This tool reads YAML descriptions of Linalg named structured operations and generates ODS declarations and C++ implementation fragments. It translates a math-oriented op schema into MLIR Linalg op definitions, indexing-map methods, region builders, parser/printer hooks, folders, effects, and speculatability methods.

## Important APIs/data structures
- YAML model structs include `LinalgOpConfig`, `LinalgOpMetadata`, `LinalgStructuredOpConfig`, `LinalgOperandDef`, `LinalgIndexingMapsConfig`, `ScalarAssign`, `ScalarExpression`, and `ScalarFn`.
- Enums `LinalgOperandDefKind`, `LinalgIteratorTypeDef`, and `ScalarFnKind` encode operand usage, iterator kind, and scalar function arity/kind.
- LLVM YAML traits map the YAML schema into the C++ structs, including custom `SerializedAffineMap` parsing through `mlir::parseAttribute`.
- `GenerationContext` carries `MLIRContext`, diagnostic location, and optional ODS/C++ output streams.
- Generator functions include `generateNamedGenericOpOds`, `generateNamedGenericOpDefns`, and `generateOp`.

## Control flow
`main` parses options, opens the YAML input, parses document-list YAML into `opConfigs`, opens requested output files, and generates each op. ODS generation emits op declarations, attributes, builders, interfaces, and extra methods. C++ generation emits iterator type methods, indexing map methods, region argument counts, library-call names, optional dynamic-indexing attribute verification, region builders from scalar assignments, parse/print methods, and folder/effect/speculatability implementations.

## Dependencies
The tool depends on MLIR affine map parsing/printing, diagnostics, `MLIRContext`, file utilities, LLVM YAML traits, command-line parsing, and `ToolOutputFile`. Generated code assumes Linalg infrastructure such as `LinalgStructuredBase_Op`, `buildStructuredOp`, `RegionBuilderHelper`, `utils::IteratorType`, `simplifyAffineMap`, named structured op parse/print helpers, and memory-effect utilities.

## Integration points
This is a build-time generator in the Linalg named-op pipeline. It consumes YAML generated from the Python Linalg op DSL and emits pieces included by Linalg ODS/C++ sources. It bridges serialized affine maps and scalar expression trees to compile-time C++ methods.

## Risks
The schema is implemented locally rather than in a shared header, so YAML producers and this parser must remain manually synchronized. Some generated indexing maps are built by parsing affine map strings in generated C++ and are noted as needing improvement before broader use. The generator asserts several invariants, such as default function attributes and index attribute sizes, so malformed YAML can crash in assertion-enabled builds. Rank-polymorphic behavior is inferred from empty iterator types.

## Test/build signals
Signals include successful parsing of YAML, creation of `-o-ods-decl` and/or `-o-impl` output, and no diagnostics from `generateOp`. CMake builds the tool and host-tool target; downstream Linalg builds validate that generated ODS and C++ compile.
