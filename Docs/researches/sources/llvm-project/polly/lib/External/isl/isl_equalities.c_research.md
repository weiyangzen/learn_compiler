# Research: sources/llvm-project/polly/lib/External/isl/isl_equalities.c

## Purpose

`isl_equalities.c` implements matrix transformations for solving and removing integer equalities and modulo constraints. It computes parameter and variable compression matrices, applies equality-removing preimages to basic sets, and detects residue classes for dimensions.

## Important APIs and Data Structures

- Parameter compression APIs: `isl_mat_parameter_compression()` and `isl_mat_parameter_compression_ext()`.
- Variable compression APIs: `isl_mat_final_variable_compression()` and `isl_mat_variable_compression()`.
- Basic-set API: `isl_basic_set_remove_equalities()`.
- Residue APIs: `isl_basic_set_dim_residue_class()`, `isl_set_dim_residue_class()`, and `isl_set_dim_residue_class_val()`.
- Key internal helpers: `particular_solution()`, `parameter_compression_1()`, `parameter_compression_multi()`, `empty_compression()`, `insert_parameter_rows()`, `return_with_identity()`, and `compress_variables()`.
- Core data structures are `isl_mat`, `isl_vec`, `isl_basic_set`, `isl_set`, and `isl_val`.

## Control Flow

Modulo parameter compression first computes a particular integer solution using Hermite normal form. If no integer solution exists, it returns a zero-column transformation. Otherwise it reduces common row factors, drops vacuous rows, computes either identity, one-row lattice, or multi-row lattice compression, normalizes through Hermite form, and inserts the particular solution as the affine constant column.

Variable compression extracts equality rows, computes a unimodular transformation with Hermite normal form, checks integrality of the transformed constants, builds a forward transform from reduced variables to original variables, and optionally builds an inverse transform. `isl_basic_set_remove_equalities()` Gaussian-eliminates the input, detects empty sets, then applies the compression as a preimage to remove equality-constrained dimensions.

Residue-class detection analyzes fixed dimensions first, then derives modular constraints from equality Hermite normal form. For union sets it combines per-basic-set residues by gcd of moduli and residue differences.

## Dependencies

This file depends on private matrix/vector/value/map structures, sequence arithmetic, Hermite normal form, right inverses, affine matrix products, Gaussian elimination, preimage operations, and `isl_equalities.h`.

## Integration Points

Equality compression is used by convex-hull code to factor affine hulls and by other ISL transformations that need lower-dimensional representations without losing integer points. Residue detection exposes congruence information for simplification and analysis clients.

## Risks

The algorithms rely on exact divisibility checks after rational matrix products; accepting a non-integral solution would introduce invalid integer points, while rejecting a valid one would over-constrain sets. Matrix row/column offsets distinguish constants, parameters, and variables, making off-by-one errors severe. Zero-column matrices represent emptiness/no solution and must be handled consistently by callers.

## Test and Build Signals

Build signals include linkage with matrix Hermite/inverse operations and value constructors. Runtime signals include correct compression for satisfiable and unsatisfiable equalities, inverse transforms when requested, preservation of integer points after equality removal, correct fixed-value/modulo residue reporting, and robust behavior for empty sets, no equalities, no parameters, and mixed union pieces.
