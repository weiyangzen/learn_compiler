# Research: sources/llvm-project/polly/lib/Support/SCEVValidator.cpp

## Purpose

`SCEVValidator.cpp` decides whether a ScalarEvolution expression can be represented safely by Polly and extracts the parameters, loops, values, and dependence signals needed by later SCoP modeling. It is the conservative filter that runs before affine conversion.

## Important APIs and Data Structures

- `SCEVType::TYPE` classifies expressions as `INT`, `PARAM`, `IV`, or `INVALID`.
- `ValidatorResult` carries the classification plus parameter SCEVs.
- `SCEVValidator` is a `SCEVVisitor` that validates constants, casts, arithmetic, add recurrences, min/max, divisions, remainders, loads, unknowns, and unsupported scalable-vector forms.
- Public helpers include `findLoops`, `findValues`, `hasScalarDepsInsideRegion`, `isAffineExpr`, `isAffineConstraint`, `getParamsInAffineExpr`, `extractConstantFactor`, `tryForwardThroughPHI`, and `getUniqueNonErrorValue`.
- Traversal helpers include `SCEVInRegionDependences`, `SCEVFindLoops`, and `SCEVFindValues`.

## Control Flow

Validation recursively visits a SCEV and merges child classifications. Multiplication allows at most one non-integer dimension unless a product of parameters is treated as a parameter. Add recurrences inside the region must be affine and have integer recurrence parts; add recurrences outside the region become parameters. Loads inside the region can be recorded as invariant loads when an invariant-load set is supplied. Public `isAffineExpr` rejects `SCEVCouldNotCompute`, runs the validator, and reports validity.

## Dependencies

The file depends on `SCEVValidator.h`, `ScopDetection`, LLVM `RegionInfo`, `ScalarEvolution`, SCEV expression classes, debug support, and Polly global options such as `PollyAllowUnsignedOperations`. It shares aliases and invariant-load sets with `ScopHelper.h`.

## Integration Points

SCoP detection and construction use this module to reject non-affine bounds and constraints, collect parameters later consumed by `SCEVAffinator`, identify scalar dependencies inside a region, and simplify PHIs in error-block scenarios. `canSynthesize` in `ScopHelper.cpp` calls `hasScalarDepsInsideRegion` to decide whether a value can be regenerated from SCEV.

## Risks

The validator must be at least as strict as the affinator. Accepting unsupported unsigned max/min or non-affine recurrence patterns would hit unreachable paths later or, worse, produce invalid models. Load handling is context-sensitive: invariant loads are treated as parameters only when the caller is prepared to hoist/check them. The SDiv/SRem value finder logic is delicate because operands and constants must be interpreted consistently.

## Test and Build Signals

Tests should cover accepted affine constraints, rejected non-affine multiplication, recurrence scope rules, unsigned-operation policy, invariant loads, SDiv/SRem by constants, PHI forwarding through error blocks, and parameter extraction. Debug output under `polly-scev-validator` should explain invalid classifications for rejected expressions.
