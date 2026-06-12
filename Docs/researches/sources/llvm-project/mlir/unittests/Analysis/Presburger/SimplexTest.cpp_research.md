# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/SimplexTest.cpp

## Purpose
This file tests the Presburger simplex implementations used for feasibility, redundancy, sampling, and lexicographic reasoning. It covers rollback after emptiness, equality and inequality insertion, unboundedness, integral sample recovery, redundancy marking, inequality classification, subset checks, division variables, and lexicographic inequality types.

## Important APIs/Data Structures
The tests use `SimplexBase`, `Simplex`, `LexSimplex`, `IntegerPolyhedron`, `PresburgerRelation`, `Simplex::IneqType`, and helper parser/utilities. Local wrappers add constraints from coefficient arrays and expose `isRedundantInequality`, `isRedundantEquality`, `isSeparateInequality`, and `findIneqType`.

## Control Flow
Tests create simplex instances from explicit constraints or parsed polyhedra, then apply incremental constraints and inspect feasibility or redundancy state. Rollback tests deliberately add separating constraints and verify the previous state is restored. Redundancy tests cover sign variants, repeated constraints, loop-nest-like constraints, and regression cases. LexSimplex tests inspect lexicographic classification behavior.

## Dependencies
The file depends on local `Parser.h` and `Utils.h`, `mlir/Analysis/Presburger/Simplex.h`, `MLIRContext`, gtest/gmock, and optional values for sample-point results.

## Integration Points
Simplex is a core engine for Presburger emptiness, redundancy removal, optimization, and set/relation simplification. This file provides direct algorithm-level signals beneath the higher-level polyhedron and set tests.

## Risks
Simplex algorithms are sensitive to pivot choices, rollback bookkeeping, and exact integer/rational distinctions. Some tests assert specific classification outcomes for edge cases, so algorithmic refactors must preserve semantic classifications or update expectations carefully.

## Test/Build Signals
Passing `SimplexTest.*` indicates feasibility, redundancy, and lexicographic simplex behavior remains stable. High-value signals include `emptyRollback`, `addInequality_rollback`, `isUnbounded`, `getSamplePointIfIntegral`, `isMarkedRedundant*`, `pivotRedundantRegressionTest`, `IsRationalSubsetOf`, and `LexIneqType`.
