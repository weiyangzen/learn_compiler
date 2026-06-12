# Research: sources/llvm-project/polly/lib/External/isl/isl_union_eval.c

## Purpose
This template-backed implementation evaluates a union expression at a point and returns an `isl_val`. It handles ordinary points by summing matching part evaluations and void points by returning NaN.

## Important APIs/Data Structures
The file includes `isl_union_macro.h` and uses macros `UNION`, `PART`, `FN`, and `S`. It defines `S(UNION,eval_data)` with an `isl_point *pnt` and accumulated `isl_val *v`. Helper functions are `eval_void`, `eval_entry`, and the public `FN(UNION,eval)`.

## Control Flow
`FN(UNION,eval)` checks whether the point is void. For void points, it frees inputs and returns `isl_val_nan`. Otherwise it initializes the accumulator to zero, iterates parts on the point’s space with `foreach_on_domain`, adds each `PART_eval` result, frees the union and point, and returns the accumulated value.

## Dependencies
It depends on union macro definitions, `isl_point`, `isl_val`, part-level `eval`, union-level `foreach_on_domain`, and isl ownership conventions.

## Integration Points
This code becomes concrete `isl_union_*_eval` implementations for union expression families. It relies on domain filtering to evaluate only relevant parts.

## Risks
The accumulation assumes at most one matching part contributes a nonzero value. If overlapping parts evaluate nonzero, the result is additive rather than conflict-detecting. Error cleanup depends on `isl_stat_non_null`.

## Test/Build Signals
Tests should cover void points returning NaN, ordinary matching domains returning the part value, and error propagation when part evaluation fails.
