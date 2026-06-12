# Research: sources/llvm-project/polly/include/polly/Support/SCEVAffinator.h

## Purpose

`SCEVAffinator.h` declares `SCEVAffinator`, the component that translates LLVM ScalarEvolution expressions into ISL piecewise affine expressions plus invalidity domains. It is a bridge between LLVM SCEV reasoning and Polly's polyhedral representation.

## Important APIs/Data Structures

- `PWACtx`: `std::pair<isl::pw_aff, isl::set>`, where the first element is the translated expression and the second element is the domain where that translation is invalid.
- `SCEVAffinator`: final visitor class inheriting from `llvm::SCEVVisitor<SCEVAffinator, PWACtx>`.
- `getPwAff`: public entry point for translating a `llvm::SCEV`.
- `takeNonNegativeAssumption`: records or folds assumptions that a translated expression is non-negative.
- `interpretAsUnsigned`: adjusts interpretation of a translated expression to unsigned width.
- `hasNSWAddRecForLoop`: exposes cached no-signed-wrap AddRec knowledge.
- `CacheKey`: pair of `const llvm::SCEV *` and `llvm::BasicBlock *`.
- Visitor methods for constants, casts, arithmetic, min/max, AddRec, unknowns, and explicit signed division/remainder instructions.

## Control Flow

Clients call `getPwAff`, optionally providing the basic block, an assumption recorder, and whether the block domain is already known to hold. Internally the class caches expression/block translations and dispatches through SCEV visitor methods. Helper methods build always-valid contexts, add modulo semantics, check wrapping, and decide when exact modulo tracking is needed.

The visitor methods return a `PWACtx` for each SCEV node type. Translation state includes the current block, whether evaluation is inside the block's domain, the current SCoP, loop information, ScalarEvolution, and target data layout.

## Dependencies

The header includes:

- `polly/Support/ScopHelper.h` for `RecordedAssumptionsTy` and related Polly support types.
- `llvm/Analysis/ScalarEvolutionExpressions.h` for SCEV visitor and expression classes.
- `isl/isl-noexceptions.h`.

It forward-declares `polly::Scop` and uses LLVM `LoopInfo`, `ScalarEvolution`, `BasicBlock`, `Loop`, `Type`, and SCEV node classes.

## Integration Points

`SCEVAffinator` is used by Polly code that needs affine ISL forms for scalar expressions, bounds, access functions, and assumptions. Its assumptions integrate with Polly's recorded-assumption mechanism so invalid domains can later become assumed or restricted context. It also depends on the SCoP and loop scope to distinguish values valid only inside a statement domain from values needed before domain construction.

## Risks

- The invalid-domain half of `PWACtx` is essential; dropping it can make generated polyhedral constraints unsound.
- `IsInsideDomain` must be false when translating expressions used to build domains or outside statements. Using true too early can hide assumptions that need to hold before a domain is known.
- Wrapping and unsigned interpretation are subtle. Incorrect modulo handling can change program semantics for fixed-width integer expressions.
- The cache key includes the basic block, so callers must pass consistent block context to avoid reusing expressions in an invalid scope.

## Test/Build Signals

The header guard is `POLLY_SCEV_AFFINATOR_H`. Compile coverage requires all visitor declarations to match LLVM SCEV class names. Behavioral tests should exercise wrapping, AddRec translation, unsigned casts, unknown values, and signed division/remainder handling because these are explicitly modeled in the interface.
