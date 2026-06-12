# Research: sources/llvm-project/polly/lib/External/isl/isl_convex_hull.c

## Purpose

`isl_convex_hull.c` implements convex-hull and simple-hull construction for ISL maps and sets, plus related boundedness, lineality, and redundancy utilities. It supports exact convex hulls through wrapping/Fourier-Motzkin strategies and cheaper hull over-approximations based on shared or translated constituent constraints.

## Important APIs and Data Structures

- Exact hull APIs: `isl_map_convex_hull()`, `isl_set_convex_hull()`, `isl_map_polyhedral_hull()`, and `isl_set_polyhedral_hull()`.
- Redundancy and boundedness APIs: `isl_basic_map_remove_redundancies()`, `isl_basic_set_remove_redundancies()`, `isl_map_remove_redundancies()`, `isl_set_remove_redundancies()`, `isl_basic_set_is_bounded()`, `isl_basic_map_image_is_bounded()`, and `isl_set_is_bounded()`.
- Lineality APIs: `isl_basic_set_lineality_space()` and `isl_set_combined_lineality_space()`.
- Simple hull APIs: `isl_map_simple_hull()`, `isl_set_simple_hull()`, `isl_map_unshifted_simple_hull()`, `isl_set_unshifted_simple_hull()`, `isl_basic_map_plain_unshifted_simple_hull()`, `isl_map_plain_unshifted_simple_hull()`, `isl_set_plain_unshifted_simple_hull()`, `isl_map_unshifted_simple_hull_from_map_list()`, `isl_set_unshifted_simple_hull_from_set_list()`, and `isl_set_bounded_simple_hull()`.
- Internal helpers include `isl_set_wrap_facet()`, `initial_facet_constraint()`, `compute_facet()`, `extend()`, `convex_hull_pair_elim()`, `convex_hull_pair_pointed()`, `modulo_lineality()`, and `modulo_affine_hull()`.
- `struct max_constraint` tracks common candidate facets by linear part and maximum constant term.
- `struct sh_data` and `struct sh_data_entry` cache per-basic-set hash tables and tableaux during simple-hull bound checks.
- `struct ineq_cmp_data` carries normalized inequality comparison state for hash-table and sort callbacks.

## Control Flow

Exact map hull construction first detects equalities, aligns divs, converts the map to an underlying set, computes the affine hull, and either factors out affine equalities with `modulo_affine_hull()` or calls `uset_convex_hull()`. The resulting basic set is converted back to the original map space and marked with equality/redundancy flags.

`uset_convex_hull()` handles zero-dimensional, single-disjunct, and one-dimensional cases directly. For bounded full-dimensional sets it can use the wrapping algorithm: build a prototype hull from common facets, find an initial bounding facet, then repeatedly compute ridges of known facets and wrap around them to discover adjacent facets. For unbounded sets it computes combined lineality, projects nontrivial lineality out, and combines pairs of basic sets with pointed-hull or Fourier-Motzkin elimination logic.

Simple hull construction hashes constraints from each disjunct, tests whether a candidate inequality bounds every disjunct through cached tableaux and LP minimization, optionally relaxes constants for shifted hulls, and adds only useful bounds. Plain unshifted variants keep only constraints shared across all disjuncts after dropping unknown-div constraints and aligning known divs.

## Dependencies

This file depends on ISL context/options, private map/basic-map structures, LP/tableau internals, matrices/vectors, sequence arithmetic, equality compression from `isl_equalities.h`, hash tables, sorting, and conversion templates included as C fragments (`bset_to_bmap.c`, `bset_from_bmap.c`, and `set_to_map.c`).

## Integration Points

The convex hull APIs are central set/map operations used by Polly and other ISL clients that need a single polyhedral over-approximation of unions. The file integrates with equality detection, div alignment/removal, affine hull computation, preimage transformations, LP solving, tableau redundancy detection, and cached simple hulls stored on `isl_map`.

## Risks

Hull algorithms are sensitive to dimension offsets, homogeneous-coordinate conventions, and sign normalization. Wrapping assumes full-dimensional bounded input after affine-hull factoring, while unbounded paths rely on correct lineality projection and valid homogeneous directions. Simple hull code mutates temporary equality rows by negating them during hashing, so failures in restoration or alias assumptions can corrupt constraints. Cache correctness depends on invalidation elsewhere when maps are copied or modified.

## Test and Build Signals

Build signals include successful compilation with the private ISL headers and included C conversion fragments. Runtime signals include convex hulls preserving all disjuncts, exact hulls for 0D/1D/bounded/unbounded cases, correct empty-map handling, no redundant constraints after `remove_redundancies`, stable simple-hull caching, and regression coverage for maps with parameters, aligned divs, affine hull equalities, unknown divs, and unbounded rays.
