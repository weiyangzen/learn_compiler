# Research: sources/llvm-project/polly/include/polly/Support/SCEVValidator.h

## Purpose

`SCEVValidator.h` declares utilities that decide whether LLVM ScalarEvolution expressions and constraints are affine enough for Polly's SCoP modeling. It also exposes helpers to extract loops, values, parameters, and constant factors from SCEV expressions.

## Important APIs/Data Structures

- `findLoops`: collects loops referenced by a SCEV.
- `findValues`: collects values referenced by `SCEVUnknown` nodes.
- `hasScalarDepsInsideRegion`: detects whether a SCEV depends on instructions inside a region.
- `isAffineExpr`: checks whether a SCEV is affine in a region and loop scope.
- `isAffineConstraint`: checks whether an LLVM value describes an affine constraint.
- `getParamsInAffineExpr`: extracts parameters used by an affine expression.
- `extractConstantFactor`: splits a multiplication into constant factor and remainder.
- `tryForwardThroughPHI`: tries to resolve PHI values when incoming error-block paths can be ignored.
- `getUniqueNonErrorValue`: returns the unique non-error incoming PHI value when available.
- `ParameterSetTy` and `InvariantLoadsSetTy` are imported through `ScopHelper.h`.

## Control Flow

The header declares analysis routines rather than implementations. The intended flow is:

1. Inspect a SCEV for loops and values.
2. Check for scalar dependencies inside the candidate region.
3. Validate expressions and branch constraints as affine.
4. Extract parameter sets for accepted affine expressions.
5. Optionally simplify PHI-derived expressions by forwarding through non-error incoming values.

## Dependencies

The file includes `polly/Support/ScopHelper.h`, which supplies Polly assumption, parameter, invariant-load, and LLVM analysis support types. It forward-declares `llvm::SCEVConstant` and `polly::ScopDetection`.

## Integration Points

These declarations are used by SCoP detection and modeling paths to reject non-affine expressions or record the parameters needed for an affine representation. The PHI/error-block helpers integrate with ScopDetection-specific knowledge about error blocks, allowing some expressions to become affine after unreachable/error paths are excluded.

## Risks

- Allowing loops through `hasScalarDepsInsideRegion` changes dependence classification; the `AllowLoops` flag must match the caller's region semantics.
- Forwarding through PHIs is only sound when error-block knowledge is correct.
- `isAffineConstraint` has an `OrExpr` flag, so Boolean expression structure matters for correctness.
- Invariant loads must be accounted for through `InvariantLoadsSetTy`; ignoring them can classify expressions incorrectly.

## Test/Build Signals

The header guard is `POLLY_SCEV_VALIDATOR_H`. Build compatibility depends on `ScopHelper.h` providing all aliases used in signatures. Behavioral coverage should focus on affine/non-affine SCEVs, PHIs with error incoming paths, invariant loads, and multiplicative expressions with constant factors.
