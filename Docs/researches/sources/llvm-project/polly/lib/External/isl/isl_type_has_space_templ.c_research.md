# Research: sources/llvm-project/polly/lib/External/isl/isl_type_has_space_templ.c

## Purpose
This template generates a predicate checking whether a single isl object has a given `isl_space`.

## Important APIs/Data Structures
Macro `TYPE` selects the concrete isl object type. The generated `FN(TYPE,has_space)` compares `FN(TYPE,peek_space)(obj)` with the supplied `isl_space *` using `isl_space_is_equal`.

## Control Flow
The function peeks the object’s space and immediately returns the equality result. It does not take ownership of either argument.

## Dependencies
The includer must define `TYPE` and token-pasting macro `FN`, and the concrete type must expose `peek_space`. It depends on `isl_space_is_equal` and isl keep annotations.

## Integration Points
Generated `has_space` predicates are basic validation helpers used by higher-level APIs before aligning, combining, or converting typed isl objects.

## Risks
The predicate checks complete space equality. APIs that only need tuple compatibility or parameter compatibility should not use this helper without considering over-strict rejection.

## Test/Build Signals
The generated function should return true for an object’s own space and false for a distinct space. Compile errors indicate missing peek-space support for the selected type.
