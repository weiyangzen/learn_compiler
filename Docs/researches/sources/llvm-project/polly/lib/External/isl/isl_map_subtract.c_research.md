# Research: sources/llvm-project/polly/lib/External/isl/isl_map_subtract.c

## Purpose

`isl_map_subtract.c` implements map/set difference, complement, disjointization, subset testing, and singleton-point extraction helpers. Its core operation computes `A \ B` by iteratively splitting a basic map against the non-redundant constraints of each basic map in the subtracting map.

The file uses isl tableaux to avoid generating unnecessary pieces and to detect when a difference is empty or non-empty.

## Important APIs and Data Structures

- `expand_constraint()` maps a constraint from one basic map's div layout into a tableau/basic-map layout with potentially different div positions.
- `tab_add_divs()`, `tab_add_constraints()`, and `tab_add_constraint()` extend an `isl_tab` with divs and constraints from another basic map.
- `struct isl_diff_collector` abstracts how difference pieces are consumed.
- `basic_map_collect_diff()` is the central backtracking difference engine.
- `struct isl_subtract_diff_collector` collects produced pieces into an `isl_map`.
- Public difference APIs include `isl_map_subtract()`, `isl_set_subtract()`, `isl_map_subtract_domain()`, and `isl_map_subtract_range()`.
- Empty-difference and subset helpers include `basic_map_diff_is_empty()`, `map_diff_is_empty()`, `isl_map_is_subset()`, and `isl_set_is_subset()`.
- Disjointization and complement APIs include `isl_map_make_disjoint()`, `isl_set_make_disjoint()`, `isl_map_complement()`, and `isl_set_complement()`.
- Singleton helpers include `isl_basic_map_plain_is_singleton()`, `isl_map_plain_is_singleton()`, and `singleton_extract_point()`.

## Control Flow

`isl_map_subtract()` first aligns parameters, checks equal spaces, returns an empty map for obviously equal operands, and returns `map1` unchanged for disjoint operands. Otherwise it computes divs, removes empty parts, and subtracts `map2` from each basic-map disjunct in `map1`. If `map1` is known disjoint, pieces are unioned with `isl_map_union_disjoint()`; otherwise normal union is used.

`basic_map_collect_diff()` drives the detailed splitting. It builds a tableau for the current source basic map, then descends one level per basic map in the subtracting map. At each level, it adds the subtracting basic map's divs and constraints to the tableau. If there is no intersection, it advances. If there are non-redundant constraints, it branches by adding earlier constraints normally and the current constraint's opposite, producing the standard decomposition of a set difference. At leaf nodes it updates a basic map from the tableau, simplifies/finalizes it, filters empties, and passes non-empty pieces to the collector.

Subset testing reuses the difference engine. `map_diff_is_empty()` checks whether each basic-map piece of `map1` has empty difference with `map2`. Singleton maps get a faster path: extract the only point from triangular equality form and test whether it is contained in any basic map of `map2`.

`isl_map_make_disjoint()` incrementally subtracts already collected pieces from each later disjunct, yielding a disjoint union.

## Dependencies

The file depends on `isl_map_private.h`, sequence helpers, public map/set APIs, tableau support, point internals, vector internals, and set/map conversion templates. It calls simplification, finalization, div ordering/computation, empty-part removal, disjointness, equality/space checks, point containment, and map union APIs.

## Integration Points

This file provides the difference operations used by higher-level set algebra and by subset/disjointization logic. It integrates with `isl_map_simplify.c` through `isl_basic_map_simplify()`, `isl_basic_map_finalize()`, `isl_map_is_disjoint()`, and related private helpers. It also relies on `isl_tab` to represent evolving split pieces without eagerly materializing every intermediate basic map.

Domain and range subtraction are implemented by building a universe map in the original map space, intersecting its domain or range with the supplied set, and subtracting that extended map from the original.

## Risks

The backtracking algorithm mutates tableau state and rolls back snapshots at each level. Incorrect snapshot management can either miss pieces or duplicate constraints. Constraint expansion must correctly map div coefficients, including the theoretical case where multiple source divs map to the same target div.

The subtraction engine assumes the subtracting map has known divs after `isl_map_compute_divs()`. Unknown or misaligned divs would make constraint expansion unsound. Equality constraints are represented as pairs of inequalities in the tableau, so off-by-one errors in constraint numbering can invert or omit a branch.

Subset testing treats a collector abort as expected when a non-empty difference is found; callers must interpret the collector state rather than the raw error alone.

## Test and Build Signals

Build signals include successful linkage with tableau, point, vector, and private map helpers. Test signals include subtracting equal, disjoint, empty, universe, multi-disjunct, and div-containing maps; domain/range subtraction with compatible and incompatible spaces; complement against a universe; disjointization preserving union semantics; subset checks for singleton and non-singleton inputs; and memory-safety checks around tableau rollback and collector abort paths.
