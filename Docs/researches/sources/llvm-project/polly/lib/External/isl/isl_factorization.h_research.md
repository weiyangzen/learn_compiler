# Research: sources/llvm-project/polly/lib/External/isl/isl_factorization.h

## Purpose

`isl_factorization.h` declares the private factorizer API for decomposing basic sets into independent groups of set variables after a morphism.

## Important APIs and Data Structures

- `struct isl_factorizer` stores `bset`, `morph`, `n_group`, and `len`.
- API declarations: `isl_basic_set_factorizer()`, `isl_factorizer_get_ctx()`, `isl_factorizer_free()`, `isl_factorizer_dump()`, and `isl_factorizer_every_factor_basic_set()`.
- The iteration API accepts a callback `isl_bool (*test)(isl_basic_set *bset, void *user)`.
- Includes public `isl/set.h` and private `isl_morph.h`.

## Control Flow

The header defines the contract: compute a factorizer for a borrowed basic set, inspect/free/debug it, or iterate over the factor basic sets through a callback until one returns false or error.

## Dependencies

Consumers depend on `isl_basic_set`, `isl_ctx`, `isl_bool`, and `isl_morph`. The concrete implementation in `isl_factorization.c` depends on matrix and basic-map internals.

## Integration Points

This header is consumed by `isl_farkas.c` to optimize coefficient-space construction for product-like basic sets. It is an internal extension point for any module that needs factor-by-factor analysis.

## Risks

`struct isl_factorizer` is exposed rather than opaque, so users can accidentally depend on or mutate internal fields. Callback code receives temporary factor basic sets and must not assume they preserve all original dimensions. `n_group == 0` represents no useful factorization, not an empty factorization.

## Test and Build Signals

Build signals include successful compilation of users against `isl_morph` and set APIs. Runtime signals include valid factorizer construction, correct callback short-circuit behavior, and stable cleanup of embedded basic sets, morphs, and length arrays.
