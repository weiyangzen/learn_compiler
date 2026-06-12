# Research: sources/llvm-project/polly/lib/External/isl/isl_aff_map.c

## Purpose

This file converts affine expression objects into set/map objects. It turns `isl_aff`, `isl_multi_aff`, `isl_pw_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, and union piecewise affine containers into basic maps, maps, sets, or union maps whose output coordinates are constrained to equal the corresponding affine values.

## Important APIs/Data Structures

- `isl_basic_map_from_aff`, `isl_map_from_aff` convert one affine expression to a one-dimensional range map.
- `isl_basic_map_from_multi_aff`, `isl_map_from_multi_aff`, `isl_set_from_multi_aff` handle multi-affine expressions, with set/map wrappers validating the input space kind.
- `isl_map_from_pw_aff_internal`, `isl_map_from_pw_multi_aff_internal`, and `map_from_multi_pw_aff` assemble piecewise objects by intersecting each expression map with its piece domain and unioning or range-producting the pieces.
- `isl_union_map_from_union_pw_aff` and `isl_union_map_from_union_pw_multi_aff` lift conversions over union containers using foreach callbacks.
- `check_input_is_map` and `check_input_is_set` enforce whether an exported conversion is being used on a map-space or set-space expression.

## Control Flow

Single-affine conversion starts in `isl_basic_map_from_aff2`. It rejects NaN affine expressions, builds a basic map from the affine local space, allocates one equality, copies affine coefficients into the map equality row, negates the output coefficient from the affine denominator slot, optionally marks the basic map rational, then gausses and finalizes it.

Multi-affine conversion gets the output dimension, creates a universe map over the domain, converts each component affine through `isl_basic_map_from_aff2`, and flat-range-products each one into the accumulated map. The final basic map is reset to the multi-affine space.

Piecewise conversion creates an empty map in the piecewise object's space. For each piece, it converts the affine or multi-affine payload to a map, intersects the domain with the piece set, and appends the result with `isl_map_union_disjoint`. `isl_map_from_pw_multi_aff_internal` preserves rationality by checking whether each piece domain is rational and passing that flag into `isl_basic_map_from_multi_aff2`.

`map_from_multi_pw_aff` differs because an `isl_multi_pw_aff` stores one piecewise affine per output coordinate. It builds a universe over the shared domain, range-products the map for each coordinate, resets the final space, and intersects any explicit domain carried by the multi-piecewise-affine object.

Union conversions create an empty union map over the union expression space and add each converted ordinary map via foreach callbacks.

## Dependencies

- Public isl headers for contexts, spaces, local spaces, and union maps.
- Private structures from `isl_map_private.h`, `isl_aff_private.h`, and `isl_vec_private.h`.
- Sequence utilities from `isl_seq.h` for coefficient copying.
- Conversion include fragments `bset_from_bmap.c` and `set_from_map.c`.
- Core map operations: universe/empty construction, flat range product, domain intersection, disjoint union, reset space, finalization, and gauss elimination.

## Integration Points

This is a bridge between expression-level APIs and relation-level APIs. Schedule, code generation, and analysis code can construct relations from affine expressions without duplicating coefficient layout logic. The exported `*_as_map`, `*_as_set`, and `*_as_union_map` functions are alternate API names used when a conversion is conceptually a method on the expression object.

The file also relies on private affine vector layout from `isl_aff_private.h`, so changes to `struct isl_aff` coefficient ordering must be reflected here.

## Risks

- `isl_basic_map_from_aff2` manipulates equality rows directly using private vector offsets; off-by-one errors would corrupt constants, output coefficients, or div coefficients.
- NaN affine expressions are explicitly invalid; callers that propagate NaN to conversion will receive an error.
- Piecewise conversion assumes disjoint piece domains for `isl_map_union_disjoint`; overlapping pieces would violate the intended representation.
- The set/map exported wrappers free their input on a space-kind mismatch, so caller ownership expectations must follow isl take semantics.
- Rational handling is per piece for `isl_pw_multi_aff`; failing to preserve it would change integer versus rational interpretation.

## Test/Build Signals

- Build signals include successful compilation against private isl structures and all generated public prototypes.
- Unit tests should cover affine-to-map coefficient placement, NaN rejection, set-space versus map-space validation, rational piece domains, and empty piecewise expressions.
- Round-trip style tests can evaluate whether the constructed map contains exactly pairs where output coordinates equal the source affine expression on each piece domain.
