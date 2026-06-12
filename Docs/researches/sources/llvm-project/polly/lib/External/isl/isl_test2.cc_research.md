# Research: sources/llvm-project/polly/lib/External/isl/isl_test2.cc

## Purpose
This file is a broad C++ regression test driver for isl operations exposed through `isl/cpp.h`. It validates string-parsed objects, overload resolution, equality checking, and exception reporting across space, conversion, preimage, fixed-power, box-hull, coalescing, intersection, lexmin, gist, parameter projection, reverse, scaling, and id-to-id APIs.

## Important APIs/Data Structures
The central helpers are templated `test` overloads for unary properties, unary operations, binary methods, and ternary functions. Small descriptor structs (`unary_prop`, `unary`, `binary`, `ternary`) hold input and expected-result strings. `binary_fn`, `ternary_fn`, and `arg` disambiguate overloaded method pointers. `is_equal` dispatches to `is_equal` or `plain_is_equal`, with a `multi_val` specialization.

## Control Flow
`main` builds an isl context from parsed options and iterates a vector of named test functions. Each test group uses the `C` macro to call the table-driven helpers, which construct isl objects from strings, execute the selected API, compare with expected objects, and throw `isl::exception_invalid` on mismatch.

## Dependencies
It depends on C++ standard library containers/streams/type traits and the isl C++ binding header. Tests exercise many isl object families, including `space`, `set`, `map`, `union_map`, affine expression types, `multi_val`, and `id_to_id`.

## Integration Points
This file integrates with the isl test build as an executable validating the generated C++ API surface. It is also a consumer of lower-level isl algorithms such as conversion, gist, transitive powers, and reverse-on-wrapped domains.

## Risks
Expected outputs are textual and sensitive to canonicalization changes. The helper templates depend on SFINAE overload selection; adding new equality methods can change overload resolution. Many tests catch regressions indirectly through exact printed form rather than lower-level invariants.

## Test/Build Signals
A passing run prints the test group names and exits successfully. Any mismatch throws an isl exception, reports the generated and expected result, and returns failure from `main`.
