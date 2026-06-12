# Research: sources/llvm-project/polly/lib/External/isl/isl_type_check_equal_space_templ.c

## Purpose
This template generates a space-compatibility checker for two isl object types. It reports an invalid-input error when the objects do not live in the same space.

## Important APIs/Data Structures
Macro parameters `TYPE_PAIR`, `TYPE1`, and `TYPE2` define the generated function name and argument types. The generated `FN(TYPE_PAIR,check_equal_space)` calls `FN(TYPE_PAIR,has_equal_space)` and uses `FN(TYPE1,get_ctx)` for error reporting.

## Control Flow
The function asks the generated `has_equal_space` predicate for equality. It propagates predicate errors, calls `isl_die` with `isl_error_invalid` on false, and returns `isl_stat_ok` otherwise.

## Dependencies
The includer must provide token-pasting macro `FN` and a matching `has_equal_space` implementation, typically from `isl_type_has_equal_space_templ.c`. It also depends on isl ownership annotations and `isl_stat`.

## Integration Points
This template is used by generated type-specific APIs to enforce space compatibility before binary operations or conversions proceed.

## Risks
It only checks equality as defined by the paired `has_equal_space` function. If that predicate uses the wrong peek-space accessor or ignores relevant tuple details, this checker inherits the bug.

## Test/Build Signals
Generated code succeeds silently for matching spaces. Mismatches should produce an `isl_error_invalid` diagnostic and an error status.
