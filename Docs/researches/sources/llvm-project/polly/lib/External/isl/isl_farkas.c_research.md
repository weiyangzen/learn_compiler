# Research: sources/llvm-project/polly/lib/External/isl/isl_farkas.c

## Purpose

`isl_farkas.c` converts between solution spaces and coefficient spaces using Farkas' lemma. It computes all affine constraints valid for a basic set or set, and conversely constructs the solution set satisfying all constraints represented by coefficient tuples.

## Important APIs and Data Structures

- Coefficient APIs: `isl_basic_set_coefficients()`, `isl_set_coefficients()`, and `isl_basic_set_list_coefficients()`.
- Solution APIs: `isl_basic_set_solutions()` and `isl_set_solutions()`.
- Space conversion helpers: `isl_space_coefficients()` and `isl_space_solutions()`, with prefix/unprefix helpers for coefficient dimension names.
- Core dual builder: `farkas()`, with `shift == 1` for solution-to-coefficients and `shift == -1` for coefficients-to-solutions.
- Product optimization helpers use `struct isl_coefficients_factor_data` and `struct isl_coefficients_product_data`.
- Integrates with `isl_factorizer` through `isl_basic_set_factorizer()` and `isl_factorizer_every_factor_basic_set()`.

## Control Flow

For a basic set without local variables, `isl_basic_set_coefficients()` creates the coefficient-space layout, treats parameters as regular variables internally, attempts factorization, and either computes a base Farkas dual or computes factor duals and combines them. If a factorization has a non-identity morph, the coefficient product is mapped back through the transpose inverse morph.

`farkas()` builds a rational dual basic set by introducing multiplier variables for equalities and inequalities. Equality multipliers are unrestricted, inequality multipliers are nonnegative, and an extra homogeneous-coordinate inequality is added when producing affine coefficients. It then removes divs, simplifies, finalizes, and resets the intended space in the public wrapper.

For a union set, coefficient spaces from disjuncts are intersected because a constraint is valid for the union only if it is valid for every disjunct. Solution construction applies the reverse dual and intersects solutions from coefficient disjuncts.

## Dependencies

This file depends on private map, space, affine, and matrix structures; sequence arithmetic; Farkas dual construction through basic-set constraints; factorization support; multi-affine preimage; and public set/list APIs.

## Integration Points

Coefficient and solution APIs are used by higher-level ISL analysis that reasons about valid inequalities, dual cones, and constraint systems. The factorization path integrates with `isl_factorization.c` to avoid combinatorial work on product-like spaces.

## Risks

Inputs with local variables are rejected because divs complicate coefficient semantics. Dual construction relies on rational basic sets and homogeneous-coordinate shifts; sign or offset mistakes invert the meaning of valid constraints. Product combination multiplies vertex counts across factors, so large factorizations can still grow quickly. Empty sets map to universe coefficient/solution spaces by special handling that must stay consistent with Farkas duality.

## Test and Build Signals

Build signals include linkage with factorization, matrix, affine, and list modules. Runtime signals include valid coefficient sets for bounded and unbounded polyhedra, rejection of local-variable inputs, correct round trips between coefficients and solutions, correct space names/prefixes, correct intersection behavior for unions, and product-factor results matching unfactored base duals.
