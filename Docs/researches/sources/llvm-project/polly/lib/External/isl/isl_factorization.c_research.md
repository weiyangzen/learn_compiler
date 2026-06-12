# Research: sources/llvm-project/polly/lib/External/isl/isl_factorization.c

## Purpose

`isl_factorization.c` detects whether the set variables of a basic set can be split into independent factors after a unimodular transformation. It builds an `isl_factorizer` that records the transformation and consecutive variable-group lengths, and it can iterate over the resulting factor basic sets.

## Important APIs and Data Structures

- Factorizer lifetime/access: `isl_factorizer_get_ctx()`, `isl_factorizer_free()`, and `isl_factorizer_dump()`.
- Constructors: `isl_factorizer_identity()`, internal `isl_factorizer_alloc()`, and `isl_factorizer_groups()`.
- Main analysis API: `isl_basic_set_factorizer()`.
- Iteration API: `isl_factorizer_every_factor_basic_set()`.
- `struct isl_factor_groups` tracks pivot row positions, column group representatives, group sizes, and row-to-group assignments while analyzing the Hermite matrix.
- `struct isl_factorizer` is declared in `isl_factorization.h` and stores the original basic set, morph, number of groups, and group lengths.

## Control Flow

`isl_basic_set_factorizer()` rejects local-variable inputs, handles one or fewer set variables as identity, builds a matrix from equality and inequality coefficients, and computes its left Hermite normal form with transformation matrices. It initializes each column as its own group, merges groups whose variables appear in the same constraint row, and then reorders transformation matrices so each group occupies consecutive variables. If all variables belong to one group, it returns an identity factorizer; otherwise it creates a grouped factorizer.

`isl_factorizer_every_factor_basic_set()` applies the factorizer morph to a copy of the original set, then for each group drops constraints and dimensions outside that group before invoking the caller-provided test callback.

## Dependencies

This file depends on private map/basic-set, space, matrix, and morph structures. It uses Hermite normal form, row/column swaps, dimension drops, constraint dropping, and ISL allocation/error helpers.

## Integration Points

The factorizer is used by Farkas/coefficient generation to split product spaces and compute dual constraints per independent factor. It can also support any analysis that benefits from decomposing a basic set into independent variable groups.

## Risks

The grouping logic assumes Hermite pivot positions correctly expose constraint-variable coupling. Incorrect group merging or reordering could split dependent variables and produce invalid factor analyses. The API forbids local variables; callers must remove or avoid divs before factorization. Group lengths and morph matrices must stay consistent after row/column swaps.

## Test and Build Signals

Build signals include linkage with morph and matrix internals. Runtime signals include identity factorization for inseparable or one-dimensional sets, nontrivial groups for product constraints, callback invocation on exactly the extracted factors, correct handling of parameters as non-factor variables, and no leaks across callback failure or allocation errors.
