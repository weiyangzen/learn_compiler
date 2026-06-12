# Research: sources/llvm-project/polly/lib/External/isl/isl_point.c

## Purpose

`isl_point.c` implements ISL points: reference-counted rational coordinate vectors attached to an `isl_space`. It provides allocation, copy-on-write mutation, parameter alignment, coordinate access, point enumeration over sets, containment checks, conversion between points and singleton sets, bounding boxes from two points, and point printing.

Coordinates are stored in homogeneous rational form in `isl_vec`: element zero is the common denominator and subsequent elements are numerators for all parameters and set/map dimensions.

## Important APIs And Data Structures

- `struct isl_point` is defined in `isl_point_private.h` with `ref`, `dim`, and `vec`.
- Allocation and lifetime APIs include `isl_point_alloc`, `isl_point_zero`, `isl_point_void`, `isl_point_copy`, `isl_point_dup`, `isl_point_cow`, and `isl_point_free`.
- Space/vector transfer APIs include `isl_point_peek_space`, `isl_point_get_space`, `isl_point_take_space`, `isl_point_restore_space`, `isl_point_peek_vec`, `isl_point_get_vec`, `isl_point_take_vec`, and `isl_point_restore_vec`.
- Coordinate APIs include `isl_point_get_coordinate_val`, `isl_point_set_coordinate_val`, `isl_point_get_multi_val`, `isl_point_add_ui`, and `isl_point_sub_ui`.
- Set integration APIs include `isl_set_foreach_point`, `isl_basic_map_contains_point`, `isl_map_contains_point`, `isl_set_contains_point`, `isl_basic_set_from_point`, `isl_set_from_point`, `isl_point_to_set`, `isl_union_set_from_point`, `isl_basic_set_box_from_points`, and `isl_set_box_from_points`.
- Printing is handled by `isl_printer_print_point` with the internal `print_coordinate` callback into `isl_print_space`.

## Control Flow

Allocation validates the space dimension against the coordinate vector. If the vector is larger than `1 + dim`, `isl_point_alloc` truncates the vector size after copy-on-write. `isl_point_zero` creates a denominator of one and zero numerators, while `isl_point_void` creates a point with a zero-length vector. Void points represent no concrete coordinates and are treated specially by coordinate and conversion APIs.

Mutation follows ISL copy-on-write. `isl_point_set_coordinate_val` checks range and rational value validity, then either updates the numerator under the same denominator, scales numerators when changing denominator, or normalizes the vector. `isl_point_add_ui` and `isl_point_sub_ui` update numerators in place after COW, preserving the denominator.

Parameter alignment checks whether the point's parameters match a model space. If not, it builds an `isl_reordering`, rejects models with extra parameters that the point cannot value, reorders the coordinate vector, and restores the reordered space.

Point enumeration wraps `isl_scan`. `isl_set_foreach_point` copies and canonicalizes the set with disjoint pieces and computed divs, scans each basic set, converts each scanned vector into an `isl_point`, and calls the user callback with ownership of the point.

Containment extends a point vector with values for known local divisions when a basic map has divs, then delegates to `isl_basic_map_contains`. Map and set containment compute divs first and test each disjunct.

Singleton and box construction convert points back to basic sets. `isl_basic_set_box_from_points` handles void endpoints, then allocates two inequalities per coordinate to bound the coordinate range between the two rational endpoints.

Printing handles parameters first as `[p = value] ->`, then uses `isl_print_space` with a callback that prints coordinate numerators and denominator rather than variable names.

## Dependencies

The file depends on private map, point, space, local, value, vector, and output headers. It uses `isl_scan` for enumeration, `isl_sample` indirectly through scanning infrastructure, `isl_seq` for vector arithmetic, `isl_local` for extending points with div values, and `set_to_map.c` for set/map reuse.

It also includes generated check helpers: equal-space checks for `isl_basic_map`/`isl_point`, named-parameter checks, and range checks from ISL templates.

## Integration Points

- `isl_polynomial.c` evaluates quasi-polynomials at `isl_point` objects and uses point enumeration for optimization over finite domains.
- `isl_output.c` provides `isl_print_space`, which `isl_printer_print_point` uses for consistent point tuple formatting.
- Set and map APIs use points for membership, singleton construction, and domain iteration callbacks.
- Union-set construction treats void points as empty union sets, making void points compatible with higher-level union containers.

## Risks

Void points have a valid space but no coordinate vector entries. APIs that expect coordinates must explicitly reject or special-case them; missing checks can read past the vector.

All coordinates share one denominator. Setting a coordinate with a new denominator rescales every numerator, so careless repeated mutation can grow integer sizes and requires normalization.

Containment assumes divs are known after `isl_map_compute_divs`. Unknown or inconsistent local divisions can produce error results rather than false membership.

The point callback in `isl_set_foreach_point` transfers ownership of each point to the user callback. Callback implementations must free or consume the point according to the API contract.

## Test And Build Signals

Useful tests include allocation with overlong vectors, zero and void point behavior, coordinate get/set with denominator changes, parameter alignment failure for missing parameter values, set enumeration over disjoint sets with divs, containment in maps with local divisions, singleton conversion, union-set conversion of void points, and bounding boxes between integer and rational endpoints.

Build signals should include template-generated range and space-check functions, plus compilation of `isl_printer_print_point` against `isl_output_private.h`.
