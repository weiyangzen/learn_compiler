# Research: sources/llvm-project/polly/lib/External/isl/isl_sample.c

## Purpose
Computes sample points/vectors for basic sets, sets, maps, and tableaus, including bounded, rational, factored, cone-guided, and generalized basis-reduction paths.

## Important APIs and Data Structures
Exports `isl_tab_sample`, `isl_basic_set_sample_with_cone`, `isl_tab_set_initial_basis_with_cone`, `isl_basic_set_sample_vec`, `isl_basic_set_sample_bounded`, `isl_basic_set_from_vec`, `isl_basic_map_sample`, `isl_basic_set_sample`, `isl_map_sample`, `isl_set_sample`, and point wrappers. Internals use `isl_vec`, `isl_mat`, `isl_tab`, factorization, and basis reduction.

## Control Flow
The implementation first handles trivial empty/zero/interval/equality cases, then tries bounded/tableau sampling, factorized sampling, rational sampling, and cone-guided rounding where needed. Public set/map APIs lift basic samples back into basic sets or points.

## Dependencies
Includes private context/map/point/options headers, vector/matrix APIs, sequence helpers, equality/tableau/basis-reduction internals, and factorization support. Local file signals: 1337 lines; includes `isl_ctx_private.h`, `isl_map_private.h`, `isl_sample.h`, `isl/vec.h`, `isl/mat.h`, `isl_seq.h`, `isl_equalities.h`, `isl_tab.h`; defines none declared directly.

## Integration Points
Core feasibility support for ISL sets and maps; scanning, counting, and schedule algorithms can depend on sample generation to find witnesses.

## Risks
Sampling must never report a point outside the constraints. Integer rounding in cones, basis setup, and empty/unbounded distinction are correctness-sensitive.

## Test and Build Signals
Tests should cover empty sets, singleton sets, intervals, equality-constrained sets, products/factored sets, unbounded cones, and map sampling.
