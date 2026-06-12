# Research: sources/llvm-project/polly/lib/External/isl/isl_constraint.c

## Purpose

`isl_constraint.c` implements isl constraint objects and conversions between constraints, affine expressions, basic maps, and basic sets. It also provides bound inspection/enumeration helpers used by fixed-box and other polyhedral analyses.

## Important APIs/Data Structures

- `isl_constraint` stores reference count, equality flag, local space, and coefficient vector.
- Allocation/lifecycle APIs include `isl_constraint_alloc_vec()`, `isl_constraint_alloc_equality()`, `isl_constraint_alloc_inequality()`, `isl_constraint_copy()`, `isl_constraint_cow()`, and `isl_constraint_free()`.
- Enumeration APIs include `isl_basic_map_foreach_constraint()`, `isl_basic_set_foreach_constraint()`, and list getters for known-div inputs.
- Mutation/access APIs include constant/coefficient getters and setters, `isl_constraint_negate()`, `isl_constraint_get_bound()`, and `isl_constraint_get_aff()`.
- Conversion APIs include `isl_basic_map_from_constraint()`, `isl_basic_set_from_constraint()`, `isl_equality_from_aff()`, and `isl_inequality_from_aff()`.
- Bound-pair helpers include `isl_basic_set_foreach_bound_pair()` and related active-bound context builders.

## Control Flow

Constraint allocation creates a vector sized to the local space and records whether it is an equality. Basic map/set enumeration copies each equality and inequality row into independent constraint objects before passing them to callbacks. Adding a constraint converts it to a single-constraint basic map and intersects it with the target object.

For bound-pair enumeration, the code first checks whether the target variable is defined by an equality. If not, it counts lower and upper inequalities, removes constraints involving the target dimension from a context, then builds subcontexts where each candidate lower and/or upper bound is active. These subcontexts are passed to the caller with copied bound constraints.

## Dependencies

The file depends on private map, space, affine, local-space, value, vector, and sequence APIs. It includes set/map conversion templates and list templates. It also relies on local-space routines for active div detection, div constraint checks, and div equality recognition.

## Integration Points

Public isl constraint APIs use this implementation. `isl_box.c` depends on `isl_constraint_is_lower_bound()` and `isl_constraint_get_bound()` for fixed-size box inference. Coalescing and other simplification code use defining equality/inequality detection and constraint comparison helpers.

## Risks

The implementation manually preserves div positions in `isl_basic_map_from_constraint()` by marking maps final instead of fully finalizing, which is explicitly fragile. Equality rows are treated as two inequalities in some algorithms, so sign handling must be exact. Setters require integer `isl_val` inputs. Bound extraction only works for set spaces and for constraints with a nonzero coefficient on the requested dimension.

## Test/Build Signals

Build signals include successful template generation for constraint lists and set/map conversions. Runtime signals include correct reference counting/copy-on-write behavior, round-trip conversion between affine expressions and constraints, rejection of non-integer coefficients, correct lower/upper bound detection, and bound-pair enumeration over equality, one-sided, two-sided, and unbounded cases.
