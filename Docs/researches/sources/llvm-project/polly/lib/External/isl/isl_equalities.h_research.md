# Research: sources/llvm-project/polly/lib/External/isl/isl_equalities.h

## Purpose

`isl_equalities.h` declares internal equality and compression utilities used by ISL modules that need to remove equalities or compute affine transformations describing integer solutions.

## Important APIs and Data Structures

- Matrix APIs: `isl_mat_final_variable_compression()`, `isl_mat_variable_compression()`, `isl_mat_parameter_compression()`, and `isl_mat_parameter_compression_ext()`.
- Basic-set API: `isl_basic_set_remove_equalities()`.
- Data structures: `isl_mat`, `isl_vec`, and `isl_basic_set`.
- The header provides C++ linkage guards and includes public `isl/set.h` and `isl/mat.h`.

## Control Flow

The header only declares contracts. Callers pass owned matrices/vectors/basic sets, optionally receive forward and inverse transformation matrices through output pointers, and receive transformed objects or `NULL`/zero-column matrices according to the implementation's error and no-solution conventions.

## Dependencies

Consumers depend on ISL set and matrix types plus ownership annotations. The implementations live in `isl_equalities.c` and depend on lower-level matrix and basic-set internals.

## Integration Points

This header is included by convex-hull and other transformation code that needs affine-hull factoring, equality removal, or parameter compression without exposing those helpers as broad public APIs.

## Risks

The APIs have ownership-heavy signatures and optional out-parameters that may be reset or freed on error. Callers must understand that zero-column matrices can signal an empty solution space rather than a normal transformation.

## Test and Build Signals

Build signals include successful inclusion from both C and C++ translation units. Runtime signals come from implementation users: equality removal must preserve integer semantics, output transforms must be inverses when requested, and error paths must not leak temporary matrices.
