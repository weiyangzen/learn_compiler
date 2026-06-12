# Research: sources/llvm-project/polly/unittests/Support/ISLTools.cpp

## Purpose

`ISLTools.cpp` tests Polly's iterable wrappers for ISL list-like objects, specifically iteration over the basic sets inside an `isl::set`.

## Important APIs and Data Structures

The file uses `isl::set::get_basic_set_list()`, `isl::basic_set`, `isl::ctx`, and `isl_ctx`. It adds a local `operator==` for `isl::basic_set` using `is_equal()` so GoogleMock matchers can compare semantic equality.

## Control Flow

The test constructs two basic sets, unites them into one set, asserts the union has two basic-set components, iterates over `S.get_basic_set_list()` with a range-for loop, and checks that the collected vector contains exactly the original two sets in any order.

## Dependencies

It depends on `polly/Support/ISLTools.h`, GoogleTest, GoogleMock, and ISL C++ bindings.

## Integration Points

This is direct coverage for Polly support APIs that adapt ISL containers to idiomatic C++ iteration.

## Risks

The test assumes ISL preserves two basic-set pieces for the constructed union. If ISL coalesces the sets differently, the semantic helper may still work while this test needs adjustment.

## Test and Build Signals

Passing `Support.isl_iterator` signals that `get_basic_set_list()` exposes all pieces and that range-for iteration integrates with standard C++ containers.
