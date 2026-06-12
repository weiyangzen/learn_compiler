# Research: sources/llvm-project/polly/lib/External/isl/basis_reduction_templ.c

## Purpose
This template implements the generalized basis reduction algorithm used by isl to compute reduced affine bases for bounded basic sets.

## Important APIs/data structures
The template expects macros/types such as `GBR_LP`, `GBR_type`, `GBR_lp_*`, arithmetic helpers, and rational comparisons from an includer. It implements `isl_tab_compute_reduced_basis` and `isl_basic_set_reduced_basis`, working with `isl_tab`, `isl_mat`, `isl_vec`, `isl_basic_set`, and isl integer objects.

## Control flow
The algorithm starts from an existing basis, skips equality and unbounded directions, solves LPs for current and next basis rows, computes nearest integer shifts from dual coefficient `alpha`, tests candidate row combinations, swaps basis rows when the Cook-style width criterion improves, and cuts fixed directions into the LP. `isl_basic_set_reduced_basis` builds the initial basis from equalities via Hermite form or identity, then calls the tableau reduction.

## Dependencies
It depends on isl private context, map, vector, options, and basis-reduction headers. The actual LP/rational backend is supplied by `basis_reduction_tab.c`.

## Integration points
The output basis is consumed by isl internals that need compact coordinate systems for sets, scanning, and optimization. It is part of bundled isl in Polly, not Polly-specific code.

## Risks
The template is sensitive to macro contracts and assumes the includer provides correct LP snapshot, rollback, objective, and dual-coefficient semantics. Integer/rational cleanup is manual. Algorithmic changes can affect many isl operations beyond the local file.

## Test/build signals
Relevant signals include isl reduced-basis tests, scheduler/scanner regressions, and builds with assertion-enabled isl internals. Memory-checking tests are useful because error exits traverse many cleanup paths.
