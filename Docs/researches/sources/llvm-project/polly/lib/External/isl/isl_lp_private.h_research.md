# Research: sources/llvm-project/polly/lib/External/isl/isl_lp_private.h

## Purpose
`isl_lp_private.h` declares private linear-programming solver entry points for isl basic maps, basic sets, maps, and sets.

## Important APIs/Data Structures
- Declares `isl_basic_map_solve_lp`, `isl_basic_set_solve_lp`, `isl_map_solve_lp`, and `isl_set_solve_lp`.
- Each API accepts a maximize flag, objective coefficients `isl_int *f`, denominator `isl_int denom`, optional optimum numerator/denominator outputs, and optional solution vector output.
- Uses `enum isl_lp_result` from `<isl/lp.h>` and `isl_vec` for sample solutions.

## Control Flow
- Header only; runtime behavior is implemented in `isl_lp.c`.

## Dependencies
- Includes `<isl_int.h>`, `<isl/lp.h>`, and `<isl/vec.h>`.
- Relies on opaque/basic set/map declarations available through the included isl headers.

## Integration Points
- Internal isl algorithms include this header when they need exact LP optimization over polyhedral objects.
- It provides the raw result-oriented interface beneath higher-level value-returning min/max helpers.

## Risks
- Objective vectors must have lengths matching the dimensionality expected by the solver, including local div coefficients where applicable.
- Output ownership for `sol` is caller-managed when a solution vector is requested.
- Passing `NULL` opt denominator changes rounding semantics in the implementation.

## Test/Build Signals
- Compile-time signature checks against `isl_lp.c` are the primary direct signal.
- Indirect tests should validate all result states and optional output combinations.
