# Research: sources/llvm-project/polly/lib/External/isl/isl_bound.h

## Purpose

`isl_bound.h` defines the shared state and helper API used by isl polynomial bound backends. It lets different algorithms add loose or tight piecewise fold bounds to a common accumulator.

## Important APIs/Data Structures

- `struct isl_bound` stores inputs such as `check_tight`, `wrapping`, fold type, result space, current basic set, and current fold.
- `struct isl_bound` also stores outputs `pwf` and `pwf_tight`, separating general bounds from bounds known to be exact.
- `isl_qpolynomial_cst_bound()` creates a bound for a polynomial constant over the set variables.
- `isl_bound_add()` and `isl_bound_add_tight()` append loose or tight fold results.

## Control Flow

The header has no executable flow. It defines the contract followed by `isl_bound.c`, `isl_bernstein.c`, and range-based bound code: backends consume owned inputs and update `struct isl_bound` instead of returning a standalone final result.

## Dependencies

The header includes `isl/polynomial.h`, which supplies quasi-polynomial and fold types plus `enum isl_fold`. It assumes isl ownership annotations and core type declarations are available through that include.

## Integration Points

`isl_bound.c` initializes and owns the accumulator. `isl_bernstein.c` and the range backend use the helper functions to contribute bounds. The split between `pwf` and `pwf_tight` enables final tightness reporting after all pieces have been processed.

## Risks

The struct exposes mutable internal state across files, so callers must preserve invariants around spaces, fold type, and ownership. Backends must add tight results only when the bound is genuinely exact; otherwise callers may receive incorrect tightness signals.

## Test/Build Signals

Build signals include all bounding backends agreeing on the struct layout. Runtime signals include loose/tight fold accumulation working across multiple guarded pieces and correct tightness flags from public bound APIs.
