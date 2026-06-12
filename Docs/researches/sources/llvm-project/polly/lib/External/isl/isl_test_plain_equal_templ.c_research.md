# Research: sources/llvm-project/polly/lib/External/isl/isl_test_plain_equal_templ.c

## Purpose
This template generates helper functions for testing `plain_is_equal` on a concrete isl type. It compares an existing object against a string-parsed expected object.

## Important APIs/Data Structures
Macro `BASE` selects the concrete type `isl_<BASE>`. Generated helpers include `<BASE>_plain_is_equal` and `<BASE>_check_plain_equal`. They use generated type APIs for `get_ctx`, `read_from_str`, `plain_is_equal`, and `free`.

## Control Flow
The equality helper rejects null input with `isl_bool_error`, reads the expected object in the same context, performs `plain_is_equal`, frees the temporary, and returns the boolean. The checking helper turns false or error into `isl_stat_error`, with `isl_die` on mismatches.

## Dependencies
The includer must define `BASE` and include the concrete type declarations. The template depends on isl annotations such as `__isl_keep` and on `isl_bool`/`isl_stat` conventions.

## Integration Points
This file is intended for generated or templated tests that need a uniform "plain equality against string" assertion for multiple isl object kinds.

## Risks
`plain_is_equal` is weaker or more syntactic than semantic equality for some types. The helper validates obvious equality, not necessarily mathematical equivalence after simplification.

## Test/Build Signals
Generated checks return `isl_stat_ok` only when the object is plainly equal to the string-parsed expectation. Nulls, parse errors, equality errors, or mismatches propagate as errors.
