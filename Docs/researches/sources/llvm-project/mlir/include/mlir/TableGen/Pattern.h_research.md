# Research: sources/llvm-project/mlir/include/mlir/TableGen/Pattern.h

## Purpose
Provides the core wrappers used by MLIR pattern/rewrite TableGen backends. It models pattern DAG nodes and leaves, bound symbols, source/result patterns, native code calls, constraints, variadic/either directives, and pattern metadata.

## Important APIs/Data Structures
`DagLeaf` classifies leaves as operands, attrs, properties, constants, enum cases, strings, or native code. `DagNode` models DAG operators and nested arguments. `SymbolInfoMap` records bindings for operands, attrs, properties, results, value packs, and multiple values. `Pattern` exposes source/result DAGs, constraints, benefit, supplemental patterns, and source locations. `RecordOperatorMap` caches `Operator` wrappers by TableGen record.

## Control Flow
Pattern processing starts with a `Pattern` record, walks the source DAG to bind symbols, walks result DAGs to bind generated values, validates symbol reuse, then codegen resolves each symbol into C++ value/range expressions. DenseMap specializations make DAG wrappers usable as keys while preserving pointer identity.

## Dependencies
Depends on TableGen `Argument`, `EnumInfo`, `Operator`, LLVM `DagInit`, `Init`, `Record`, DenseMap/StringMap/StringSet, and C++ optional/unordered containers. It also depends conceptually on ODS operator, constraint, property, and native-code TableGen classes.

## Integration Points
Central to declarative rewrite rule generation and any backend consuming `Pattern` records. It integrates ODS op metadata with generated matchers, rewriters, native helper calls, and supplemental pattern emission.

## Risks
Symbol binding is subtle for multi-result and variadic-of-variadic operations; incorrect handling can generate valid C++ with wrong value ranges. The shared operator map intentionally grows for the lifetime of generation, so tooling assumes bounded TableGen input size.

## Test/Build Signals
Signals are TableGen pattern-generation tests, DRR rewrite compilation, and runtime rewrite tests covering native code calls, properties, enum constants, multi-result ops, variadic/either directives, and location/return-type directives.
