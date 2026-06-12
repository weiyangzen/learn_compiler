# Research: sources/llvm-project/polly/lib/External/isl/isl_power_templ.c

## Purpose

`isl_power_templ.c` is a generic template for computing a non-zero integer power of an ISL relation-like type. The includer defines `TYPE`, and the template generates `TYPE_fixed_power`, `TYPE_fixed_power_val`, and a helper that repeatedly applies the relation to its own range. It is intended for map-like objects that support copy, free, reverse, apply-range, equality detection, coalescing, and context access.

## Important APIs And Data Structures

- `FN(TYPE,fixed_power_apply)(map1, map2)` applies a copy of `map2` to the range of `map1`, then simplifies with `detect_equalities` and `coalesce`.
- `FN(TYPE,fixed_power)(map, exp)` computes a non-zero power using exponentiation by squaring. Negative exponents reverse the relation first and compute the positive power.
- `FN(TYPE,fixed_power_val)(map, exp)` validates that an `isl_val` exponent is an integer, then delegates to `fixed_power`.
- The template relies on `isl_val_private.h` for direct access to `exp->n`.

## Control Flow

`fixed_power` rejects zero exponents. For negative exponents, it mutates the exponent to positive, reverses the relation, and recurses. For positive exponents, it iterates over bits of the exponent: if the current low bit is set, it initializes or updates `res` by applying the current map; then it halves the exponent and squares the map for the next bit. Each apply step simplifies the intermediate relation by detecting equalities and coalescing.

`fixed_power_val` is a validation wrapper. It ensures both inputs exist, checks that the value exponent is integral, passes the internal integer numerator to `fixed_power`, and frees the value object.

## Dependencies

The template requires the includer to define `TYPE` and provide functions/macros named like `TYPE_apply_range`, `TYPE_copy`, `TYPE_detect_equalities`, `TYPE_coalesce`, `TYPE_get_ctx`, `TYPE_reverse`, and `TYPE_free`. It uses the ISL context constants, especially `ctx->two`, and integer operations from `isl_int`.

## Integration Points

Map and union-map style files can include this template after defining `TYPE` to get consistent fixed-power APIs. The generated operations are useful for transitive/repeated relation composition where the exponent is known and non-zero.

The simplification step integrates with set/map canonicalization so repeated powers do not accumulate avoidable disjuncts and local variables as quickly.

## Risks

The exponent is modified in place. Callers that pass an `isl_int` they still need unchanged must copy it first.

Zero power is intentionally unsupported in this template. In relation algebra, identity construction depends on the relation space, so includers or callers need a separate identity path if zero power is required.

Negative powers require the relation type's `reverse` operation to be semantically valid. For non-invertible relations, this computes powers of the reversed relation, not a mathematical inverse function.

Template use is macro-sensitive. Missing or mismatched `TYPE_*` functions cause compile failures, while semantically incompatible implementations can produce wrong powers.

## Test And Build Signals

Build signals are template instantiation success for each includer. Runtime tests should cover exponent one, larger odd and even exponents, negative exponents, non-integer `isl_val` rejection, zero exponent rejection, and cases where repeated composition introduces equalities or redundant disjuncts that `detect_equalities` and `coalesce` should simplify.
