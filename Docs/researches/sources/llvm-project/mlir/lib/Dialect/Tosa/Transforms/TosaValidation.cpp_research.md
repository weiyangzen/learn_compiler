# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaValidation.cpp

## Purpose
Implements the TOSA validation pass. It checks function signatures, legal element types, profile and extension compliance, invalid datatype combinations, constant-operand requirements, level bounds, variable consistency, attributes, and strict TOSA specification `ERROR_IF` rules.

## Important APIs/data structures
- `TosaValidation` is the module pass adapter and owns `TargetEnv`, `TosaProfileCompliance`, `variablesMap`, and constant-operand checker callbacks.
- Helper families implement constant checks, level checks, variable checks, attribute checks, and op-specific error-if checks.
- `TargetEnv` supplies enabled extensions, profiles, levels, and spec version.

## Control Flow
The pass loads the TOSA dialect and target environment, validates all `func.func` signatures, then walks TOSA operations. For each op it validates operand/result element types, optionally checks profile/extension requirements, optionally rejects invalid datatype combinations, applies constant operand checks, level checks, attribute checks, variable declaration/read/write consistency, and strict spec checks.

## Dependencies
Depends on TOSA target environment and profile compliance APIs, TOSA ops, conversion utilities for shape constants and scatter-index uniqueness, MLIR matchers, function ops, built-in module operations, and dialect conversion headers.

## Integration Points
This is the enforcement point for many preceding TOSA transform passes. It consumes the profile compliance implementation, target environment attributes, and helpers from `ConversionUtils.cpp`. It should be run after downgrade, shape inference, constant materialization, and optional normalization passes when spec conformance is required.

## Risks
Some checks require constants and return failure if shape operands are not compile-time resolvable. The variable map is populated during a module walk, so declaration order matters for read/write checks. Strict mode enables additional region isolation and resize checks that may reject IR accepted by op verifiers for compatibility reasons.

## Test/build signals
Tests should cover target-env parsing, shape-type function signature rejection, legal/illegal element types, constant operand enforcement with and without dynamic extension, level limits, variable duplicate/undeclared/mismatched access, rescale rounding attributes, resize arithmetic constraints, isolated control-flow regions, and duplicate scatter indices.
