# Research: sources/llvm-project/polly/lib/External/isl/check_single_reference_templ.c

## Purpose
This template generates a runtime check that an isl object has a single reference and can therefore be modified in place.

## Important APIs/data structures
It expects a concrete `TYPE` macro and generated functions `TYPE_has_single_reference` and `TYPE_get_ctx`.

## Control flow
The generated `TYPE_check_single_reference` calls `TYPE_has_single_reference`, propagates errors, and emits an isl invalid-object error if the object has more than one reference.

## Dependencies
It depends on isl reference-count helpers generated elsewhere, commonly from `has_single_reference_templ.c`.

## Integration points
This check is used in object mutation APIs to enforce copy-on-write invariants before in-place changes.

## Risks
The helper assumes the object's reference count accurately reflects aliasing. Incorrect reference accounting elsewhere can make this check either too strict or unsafe.

## Test/build signals
Tests should cover mutating shared vs uniquely owned objects. Build signals are successful macro instantiation for each reference-counted isl type.
