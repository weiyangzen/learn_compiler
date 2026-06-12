# Research: sources/llvm-project/polly/lib/External/isl/isl_union_sub_templ.c

## Purpose

`isl_union_sub_templ.c` generates subtraction for union expression types. It selects between union-domain subtraction via add-and-negate and shared-domain subtraction based on whether the base expression has a default zero value.

## Important APIs and Data Structures

- The generated API is `FN(UNION,sub)`.
- It uses `DEFAULT_IS_ZERO` to choose the implementation strategy.
- It depends on `FN(UNION,add)`, `FN(UNION,neg)`, `FN(UNION,match_bin_op)`, and `FN(PART,sub)`.

## Control Flow

If `DEFAULT_IS_ZERO` is true, subtraction computes `u1 + (-u2)`, which keeps domains from both operands because missing values behave as zero. Otherwise, it calls the generic matched binary operation so only parts that exist in both operands' matching spaces contribute to the result.

## Dependencies

The file includes `isl_union_macro.h` and relies on the surrounding union instantiation to define `UNION`, `PART`, `FN`, and `DEFAULT_IS_ZERO`. It also relies on the generic union template for addition, negation, and matching support.

## Integration Points

This template connects per-part subtraction semantics to union-level arithmetic. It is included by union expression implementations that support subtraction.

## Risks

The `DEFAULT_IS_ZERO` choice is semantic, not just an optimization. A wrong value changes the result domain. The add-and-negate path depends on negation preserving part spaces, while the match-bin path depends on precise part-space matching and range compatibility checks in the shared template.

## Test and Build Signals

Tests should cover both instantiation modes if present: subtraction with overlapping domains, disjoint domains, empty operands, and matching spaces with incompatible ranges. Build signals should ensure `PART,sub` and union add/neg helpers exist for each instantiation.
