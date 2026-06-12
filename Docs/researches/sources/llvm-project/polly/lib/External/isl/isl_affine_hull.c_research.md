# Research: sources/llvm-project/polly/lib/External/isl/isl_affine_hull.c

## Purpose

This file detects implicit equalities and computes affine hulls for basic maps, basic sets, maps, and sets. It implements integer affine hull discovery, recession cone handling for unbounded sets, equality extraction from tableau state, and stride preservation when local affine hulls drop unknown divs.

## Important APIs/Data Structures

- Public entry points include `isl_basic_map_implicit_equalities`, `isl_basic_map_detect_equalities`, `isl_map_detect_equalities`, `isl_basic_map_affine_hull`, `isl_map_affine_hull`, and corresponding set wrappers.
- `affine_hull` merges two gaussed basic sets' equalities using a Karr-style affine relationship algorithm adapted to integer coefficients.
- `outside_point`, `extend_affine_hull`, `uset_affine_hull_bounded`, and `uset_affine_hull` discover affinely independent integer points.
- `isl_tab_detect_equalities` adds detected equalities back to a tableau, with special handling for unbounded tableaus.
- `isl_basic_map_make_strides_explicit` and `add_strides` encode stride constraints before unknown div removal.
- Core data structures include `isl_basic_map`, `isl_basic_set`, `isl_tab`, `isl_vec`, and `isl_mat`.

## Control Flow

Implicit equality detection for rational/basic-map cases first gausses the map, skips known-empty or already-processed maps, builds a tableau, asks the tableau to detect implicit equalities, updates the basic map from the tableau, gausses again, and marks `ISL_BASIC_MAP_NO_IMPLICIT`.

Integer affine hull construction starts from an initial sample point. For bounded sets, `uset_affine_hull_bounded` obtains or validates a sample, builds a tableau, initializes a hull from that point and adjacent contained points, then calls `extend_affine_hull`. That extension loop searches each current hull equality for a point outside the equality in either direction, adds tableau constraints for confirmed equalities, and merges newly found points into the hull through `affine_hull`.

For unbounded sets, `uset_affine_hull` first computes the recession cone. If the cone is full-dimensional, the hull is universe. Otherwise `affine_hull_with_cone` uses Hermite transforms to move unbounded directions to trailing dimensions, drops them, computes the bounded hull in the reduced space, and maps the result back.

`isl_basic_map_detect_equalities` computes equalities in the underlying set after removing known equalities, adds discovered equalities to the original basic map, updates the sample, marks equality flags, simplifies, and finalizes. `isl_map_affine_hull` then applies this per basic map, removes empty parts and unknown divs, aligns divs, recomputes local hulls, combines all basic parts with `affine_hull`, and converts the underlying-set hull back to the original map space.

Stride preservation handles unknown divs by sorting divs, extracting equalities involving unknown divs, using Hermite normal form and a rational inverse to compute integrality conditions, and adding explicit stride div/equality constraints.

## Dependencies

- Private map, context, matrix, vector, tableau, sample, and equality headers.
- Conversion fragments `bset_to_bmap.c`, `bset_from_bmap.c`, `set_to_map.c`, and `set_from_map.c`.
- Integer sequence helpers from `isl_seq.h`.
- Linear programming/tableau APIs from `isl/lp.h`, `isl_tab`, and sampling helpers.
- Matrix operations such as Hermite normal form, affine conversion, products, row/column dropping, and right inverse.

## Integration Points

This file underpins simplification and normalization throughout isl by turning implied constraints into explicit equalities. Map/set wrappers convert between set and map representations so common logic can operate on basic maps or underlying sets. The tableau equality detection entry point is also used by lower-level solver code that already has tableau state and samples.

Local affine hull computation integrates with div alignment and unknown-div removal, making it important for downstream operations that need affine hulls without losing modular stride information.

## Risks

- The hull algorithm assumes gaussed/echelon equality systems in several places; callers that bypass the expected preprocessing can trigger incorrect row operations.
- Sample management is delicate: stale, missing, or zero-length samples represent different states and influence empty-set handling.
- Unbounded handling depends on Hermite transformations and basis dimensions; mistakes can drop or reintroduce constraints in the wrong coordinates.
- Stride extraction around unknown divs is mathematically dense and uses matrix denominators and div ordering; regressions may only appear on modular constraints involving multiple divs.
- Many functions consume inputs on failure, following isl ownership conventions; callers must not reuse taken objects.

## Test/Build Signals

- Build coverage should include tableau, matrix, and map/set conversion dependencies.
- Tests should cover empty inputs, rational implicit equalities, integer-only equalities, bounded and unbounded sets, full-dimensional recession cones, maps with multiple basic maps, and unknown-div stride constraints.
- Regression signals include changes in affine hull output, missing equalities after `detect_equalities`, failure to preserve samples, or loss of modular information after `isl_map_affine_hull`.
