# Research: sources/llvm-project/polly/lib/Support/SCEVAffinator.cpp

## Purpose

`SCEVAffinator.cpp` implements conversion from LLVM `ScalarEvolution` expressions into ISL piecewise affine expressions plus invalidity domains. It is the arithmetic modeling layer used when Polly translates loop bounds, subscripts, branch conditions, and scalar expressions into the polyhedral representation.

## Important APIs and Data Structures

- `SCEVAffinator::getPwAff` is the main entry point and returns `PWACtx`, a pair of `isl::pw_aff` and invalid `isl::set`.
- `interpretAsUnsigned`, `takeNonNegativeAssumption`, `checkForWrapping`, and `addModuloSemantic` model signed, unsigned, truncation, and wrapping behavior.
- Visitor methods handle constants, pointer casts, integer casts, add/mul, affine add recurrences, signed min/max, unsigned division, signed division/remainder instructions, and unknowns.
- `CachedExpressions` memoizes by `(SCEV *, BasicBlock *)`.
- Complexity controls include `MaxDisjunctionsInPwAff`, `MaxSmallBitWidth`, and `complexityBailout`.

## Control Flow

Clients set block context and assumption storage through `getPwAff`, which derives the iterator count from the block domain and dispatches through the SCEV visitor. The visitor first extracts common constant factors, registers affine parameters in the `Scop`, translates the expression recursively, applies modulo or no-wrap checks, coalesces the result, records assumptions for invalid domains, caches the result, and returns it. Unsupported unsigned min/max forms are unreachable because validation is expected to reject them before affination.

## Dependencies

The implementation depends on `ScopInfo`, `SCEVValidator`, `GICHelper`, Polly options and assumption recording, LLVM `DataLayout` and `ScalarEvolution`, and ISL C/C++ APIs for affine expressions, sets, local spaces, and integer values.

## Integration Points

SCoP construction uses this code after `SCEVValidator` has accepted expressions. Recorded assumptions flow into Polly's SCoP context and runtime checks. `getParamsInAffineExpr` and `extractConstantFactor` from `SCEVValidator.cpp` guide parameter discovery and simplification before ISL translation. `Scop::invalidate(COMPLEXITY, ...)` is used to abandon overly complex expressions.

## Risks

Integer semantics are the central risk. Missing a wrapping, truncation, or unsigned non-negativity assumption can make a transformed SCoP unsound. Overly precise piecewise modeling can explode compile time, while `complexityBailout` invalidates the SCoP to preserve safety. The cache key must include the basic block because SCEV-at-scope and domains are context sensitive. Some visitor methods assume validation has already filtered unsupported forms.

## Test and Build Signals

Useful tests include affine add recurrences, zero/sign/truncate casts, small-width modulo arithmetic, signed division/remainder by constants, unsigned division assumptions, null pointers, parameterized expressions, and overflow-sensitive expressions. Signals include SCoP dumps showing expected affine constraints, emitted wrapping/unsigned assumptions, and no complexity regressions for piecewise min/max expressions.
