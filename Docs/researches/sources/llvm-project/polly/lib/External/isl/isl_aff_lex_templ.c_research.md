# Research: sources/llvm-project/polly/lib/External/isl/isl_aff_lex_templ.c

## Purpose

This template generates lexicographic comparison helpers for `isl_multi_pw_aff` values and for filtering an `isl_map` by comparing multi-piecewise-affine values on its domain and range. It is parameterized by `ORDER` and `STRICT_ORDER`, so the same source body can instantiate less-than, less-or-equal, greater-than, and greater-or-equal variants in the surrounding include context.

## Important APIs/Data Structures

- `FN(FN(isl_multi_pw_aff_lex,ORDER),map_on_space)` builds the comparison map on an already chosen result `isl_space`.
- `FN(FN(isl_multi_pw_aff_lex,ORDER),map)` is the public wrapper that delegates space handling and parameter alignment to `isl_multi_pw_aff_order_map`.
- `FN(FN(isl_map_lex,ORDER),at_multi_pw_aff)` filters an existing map using `isl_map_order_at_multi_pw_aff`.
- The template relies on function pointer arguments for per-coordinate `isl_pw_aff` comparisons: `isl_pw_aff_<STRICT_ORDER>_map` for all prefix coordinates and `isl_pw_aff_<ORDER>_map` for the final coordinate.

## Control Flow

The core flow is intentionally thin. The `_map_on_space` helper passes both multi-affine operands, the strict and non-strict scalar comparison callbacks, and the result space to `isl_multi_pw_aff_lex_map_on_space`. The `_map` wrapper passes `_map_on_space` into `isl_multi_pw_aff_order_map`, which handles common setup. The `isl_map_lex...at_multi_pw_aff` wrapper passes the generated multi-affine comparison function into `isl_map_order_at_multi_pw_aff`.

The lexicographic semantics are described in the file comments: earlier coordinates must be pairwise equal until the first differing coordinate, with strict comparison required before the final coordinate even when the requested order is non-strict.

## Dependencies

- Macro concatenation through `xFN`/`FN`.
- Instantiation-time macros `ORDER` and `STRICT_ORDER`.
- External comparison/orchestration helpers from the affine/map layer: `isl_multi_pw_aff_lex_map_on_space`, `isl_multi_pw_aff_order_map`, and `isl_map_order_at_multi_pw_aff`.
- Scalar piecewise-affine comparison functions generated elsewhere, such as `isl_pw_aff_<order>_map`.

## Integration Points

This file is included by other isl sources after defining order macros. It provides the generated API surface used by code that wants lexicographic ordering maps over multi-piecewise-affine schedules or expressions. The `isl_map_lex...at_multi_pw_aff` function integrates with map filtering by applying the same expression to domain and range points of an input map.

## Risks

- Correctness depends on the including file defining `ORDER` and `STRICT_ORDER` consistently; a wrong strict/non-strict pairing silently changes lexicographic semantics.
- Parameter alignment is assumed by `_map_on_space`; callers must use the higher-level wrapper or perform alignment first.
- Because this is template code, compile errors may appear only in generated instantiations and can be hard to trace back to this file.

## Test/Build Signals

- Build coverage comes from compiling all generated order instantiations that include this template.
- Functional tests should compare generated lexicographic maps for vectors with equal prefixes, first-difference coordinates, and non-strict final-coordinate equality.
- Integration tests should exercise `isl_map_lex...at_multi_pw_aff` on maps whose domain/range values fall on both sides of the requested order relation.
