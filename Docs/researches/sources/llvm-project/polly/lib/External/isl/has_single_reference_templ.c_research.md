# Research: sources/llvm-project/polly/lib/External/isl/has_single_reference_templ.c

## Purpose
This template generates a simple reference-count query for an isl object type.

## Important APIs/data structures
It expects `TYPE` and creates `TYPE_has_single_reference`. The object is expected to have a `ref` field.

## Control flow
The generated function returns `isl_bool_error` for null input and otherwise returns whether `obj->ref == 1`.

## Dependencies
It depends on the internal layout of each instantiated isl object type and the `isl_bool` convention.

## Integration points
`check_single_reference_templ.c` and in-place mutation APIs use this function to implement copy-on-write checks.

## Risks
Direct field access couples this template to object internals. Incorrect reference-count maintenance elsewhere invalidates the result.

## Test/build signals
Tests should cover null input, unique objects, and shared objects for each instantiation. Build failures indicate a type without a compatible `ref` member.
