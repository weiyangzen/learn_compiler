# Research: sources/llvm-project/polly/lib/External/isl/check_parse_fail_test_templ.c

## Purpose
This template generates tests that confirm parsing fails for a list of invalid textual isl objects of a specific base type.

## Important APIs/data structures
It relies on includer-defined `BASE`, an array named `parse_<BASE>_fail_tests`, `ARRAY_SIZE`, and generated type/function names such as `isl_<BASE>_read_from_str` and `isl_<BASE>_free`.

## Control flow
The generated check function temporarily sets isl's error mode to continue, iterates all invalid strings, attempts to parse each one, frees the result, and fails if any parse unexpectedly returns a non-null object. It restores the prior error mode before returning.

## Dependencies
It depends on isl option/error APIs and type-specific read/free functions supplied by macro expansion.

## Integration points
Included by isl unit-test sources for multiple object kinds. It complements reparse tests by checking negative parser coverage.

## Risks
The test only detects non-null parse success; parser diagnostics themselves are not checked. Macro naming must match the includer's test arrays exactly.

## Test/build signals
Generated test functions returning `isl_stat_ok` indicate all invalid fixtures were rejected. Build failures usually indicate missing test arrays or type-specific APIs.
