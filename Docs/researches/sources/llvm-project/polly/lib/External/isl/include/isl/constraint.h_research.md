# Research: sources/llvm-project/polly/lib/External/isl/include/isl/constraint.h

## Purpose
`constraint.h` declares the public API for isl equality and inequality constraints, plus operations for adding, inspecting, comparing, printing, and converting constraints.

## Important APIs/Data Structures
The central opaque type is `isl_constraint`, with list support via `ISL_DECLARE_LIST(constraint)`. APIs allocate equality/inequality constraints from local spaces, copy/free constraints, count and iterate constraints in basic maps/sets, retrieve lists, add constraints to basic maps/sets and maps/sets, query defining equalities/inequalities, access spaces, dimensions, constants, coefficients, divs, bounds, and affine forms, create constraints from affine expressions, compare constraints, and print/dump them.

## Control Flow
The header has no implementation flow. Runtime usage typically allocates or retrieves a constraint, mutates coefficients/constants, adds it to a set/map, or iterates existing constraints through callbacks. Bound-pair iteration supplies lower and upper constraints to a user callback.

## Dependencies
It includes local-space, space-type, affine-type, set-type, list, value-type, and printer headers. It references `isl_ctx`, `isl_local_space`, `isl_basic_map`, `isl_basic_set`, `isl_map`, `isl_set`, `isl_space`, `isl_val`, `isl_aff`, and `isl_printer`.

## Integration Points
Constraints are the low-level bridge between affine expressions and set/map representations. APIs such as `isl_equality_from_aff()` and `isl_constraint_get_aff()` connect this header to `aff.h`.

## Risks
Constraint validity depends on matching local spaces and dimensions. Sign conventions for lower/upper bounds and inequalities must be understood by callers. Ownership annotations on foreach callbacks and returned constraints are important to avoid leaks.

## Test/Build Signals
Tests should cover allocation, coefficient mutation, addition to sets/maps, foreach callbacks, bound queries, affine conversion, and printer output. Compilation verifies type compatibility with affine and set/map headers.
