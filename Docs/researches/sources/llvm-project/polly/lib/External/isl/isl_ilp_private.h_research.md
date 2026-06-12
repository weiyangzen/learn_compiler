# Research: sources/llvm-project/polly/lib/External/isl/isl_ilp_private.h

## Purpose

`isl_ilp_private.h` declares the internal integer linear programming solver entry point used by isl implementation files.

## Important APIs and Data Structures

- Includes `<isl_int.h>`, `<isl/lp.h>`, and `<isl/set.h>`.
- Declares `isl_basic_set_solve_ilp(__isl_keep isl_basic_set *bset, int max, isl_int *f, isl_int *opt, __isl_give isl_vec **sol_p)`.
- Uses `enum isl_lp_result` to report ok, empty, unbounded, or error.

## Control Flow

The header has no executable logic. Its declaration exposes the solver implemented in `isl_ilp.c`.

## Dependencies

It depends on isl integer, LP result, set, and vector type declarations supplied by the included headers and transitive includes.

## Integration Points

Internal modules can call the ILP solver directly when they need an optimal integer point or objective value over a basic set. `isl_fold.c` and other optimization logic can include the private LP/ILP stack as needed.

## Risks

The API mutates the objective vector for max internally in the implementation before restoring it, so callers should treat the contract carefully. Inputs must satisfy the implementation's no-parameter requirement or receive `isl_lp_error`.

## Test and Build Signals

Build signals are successful compilation of internal callers against the declaration. Runtime signals are covered by `isl_ilp.c` solver tests for finite, empty, unbounded, equality-constrained, and maximization cases.
