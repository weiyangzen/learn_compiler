# Research: sources/llvm-project/polly/lib/External/isl/isl_coalesce.c

## Purpose

`isl_coalesce.c` tries to replace unions of basic maps or basic sets with fewer disjuncts when their union can be represented exactly by a single basic map. It removes duplicates/subsets, fuses adjacent or overlapping pieces, handles integer divisions, and updates redundant/implicit constraint information.

## Important APIs/Data Structures

- `isl_map_coalesce()` is the main public map entry point; `isl_set_coalesce()` wraps it for sets.
- `struct isl_coalesce_info` stores a basic map, its tableau, affine-hull hash, status arrays, and flags for modification/removal/simplification.
- Status constants classify constraints relative to another tableau: redundant, valid, separate, cut, adjacent-to-equality, and adjacent-to-inequality.
- `enum isl_change` describes pair outcomes: no change, drop first, drop second, fuse, or error.
- `struct isl_wraps` stores generated wrapping constraints and optional coefficient bounds.
- Div-related helpers include `harmonize_divs()`, `same_divs()`, `coalesce_divs()`, `expand_tab()`, and substitution helpers for extra divs.

## Control Flow

`isl_map_coalesce()` first removes empty parts and obvious duplicates, sorts divs, creates one `isl_coalesce_info` per basic map, builds tableaus, detects implicit equalities and redundant constraints, computes affine-hull hashes, drops empty tableaus, then calls the pairwise coalescer. Afterward, `update_basic_maps()` removes dropped disjuncts, updates remaining maps from tableaus, runs Gaussian cleanup/simplification, finalizes them, and installs them back into the map.

Pairwise coalescing starts by harmonizing integer divisions. If local spaces match, `coalesce_local_pair()` classifies every constraint of each basic map against the other. It can drop subsets, fuse all-valid/cut pairs after facet checks, fuse adjacent inequality pairs, relax by one for adjacent equality cases, wrap facets around neighboring pieces, or combine adjacent hyperplanes. If local spaces differ, it may expand divs, align shifted divs, or add substituting variables so the local pair logic can still run.

## Dependencies

The file depends on private context/map/local-space/value/vector/matrix/affine structures, sequence helpers, options, equality utilities, constraint internals, and `isl_tab` tableau operations. It also includes set/map conversion templates to expose set coalescing through map coalescing.

## Integration Points

Coalescing is a core simplification step for isl maps and sets. It integrates with tableau redundancy and implicit equality detection, basic map finalization, div normalization, option flags such as `coalesce_preserve_locals` and bounded wrapping, and downstream code that benefits from fewer disjuncts.

## Risks

The correctness risk is high because coalescing must never add or remove integer points. Adjacent, relaxed, and wrapped cases depend on precise tableau classification and rollback. Integer-division handling can mark div definitions unknown, add temporary variables, or replace fixed divs with equality-like inequalities, all of which must stay synchronized between `bmap` and `tab`. Coefficient-bounded wrapping may skip otherwise possible fusions, while over-eager wrapping could introduce extra points if validity checks are wrong.

## Test/Build Signals

Build signals include successful compilation with tableau, matrix, equalities, options, and set/map conversion support. Runtime signals include unchanged semantics after coalescing, subset removal, exact fusion of adjacent boxes/polyhedra, no fusion for separated pieces, correct behavior with rational maps, preservation options for local variables, and stress tests comparing pre/post coalescing maps for equality.
