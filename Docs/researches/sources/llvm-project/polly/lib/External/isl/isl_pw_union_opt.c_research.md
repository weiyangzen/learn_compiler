# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_union_opt.c

## Purpose
Merges two piecewise objects by taking the per-domain optimum according to an element comparison, producing a union-optimized piecewise result.

## Important APIs and Data Structures
Defines helpers such as `PW_better`, `PW_extract_domains`, `PW_better_or_out`, `PW_worse_or_out`, comparison-data setup/clear/split/pair/two, `PW_merge`, and `PW_union_opt_cmp`.

## Control Flow
The algorithm extracts candidate domains, compares pairs of pieces to split regions where one element is better, tracks better/worse/outside regions, then merges the surviving pieces into the result while preserving disjointness.

## Dependencies
Includes `isl_pw_macro.h`; relies on `isl_set`, `isl_set_list`, element comparison callbacks, and piecewise add-disjoint/merge behavior. Local file signals: 360 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Supports max/min-like union operations for concrete piecewise expression types where overlapping pieces must be resolved by value comparison.

## Risks
Domain splitting can grow combinatorially and is sensitive to comparison correctness. Cleanup of nested comparison data is important on early exits.

## Test and Build Signals
Tests should include disjoint inputs, fully overlapping inputs, partially overlapping inputs, equal-valued pieces, and multi-piece comparisons.
