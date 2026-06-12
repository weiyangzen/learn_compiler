# Research: sources/llvm-project/third-party/boost-math/include_private/boost/math/tools/test.hpp

## Purpose
This private test helper evaluates numerical functions against expected values, records relative-error statistics, and bridges Boost.Math exception behavior with Boost.Test assertions.

## Important APIs/data structures
`test_result<T>` wraps `boost::math::tools::stats<T>` and tracks the worst-case row index. `calculate_result_type<A>` derives a scalar value type from a row container. `relative_error`, `set_output_precision`, and `print_row` support diagnostics. `test` and `test_hetero` run row-wise comparisons. `test_check_throw` overloads validate errno and fallback return values under exception-free configurations. `BOOST_MATH_CHECK_THROW` maps to either `BOOST_CHECK_THROW` or exception-free checks.

## Control flow
`test` and `test_hetero` iterate over all rows, call a test functor, normalize underflow/overflow exceptions, compute expected values, measure relative difference, emit diagnostics for unexpected exceptions, non-finite results, or gross errors, and update aggregate statistics. Exception-free throw checks inspect `errno` and returned fallback values.

## Dependencies
It depends on Boost.Math config, stats, fpclassify, relative difference, policy error handling, Boost.Test `test_tools`, and standard exception/I/O/formatting headers.

## Integration points
Boost.Math test programs can feed generated arrays or `test_data` rows into these helpers. The helpers integrate with Boost.Test through `BOOST_ERROR`, `BOOST_CHECK`, and `BOOST_CHECK_THROW`, so they affect test status without defining test cases themselves.

## Risks
The gross-error threshold `err > 0.5f` is a coarse guard and does not replace per-test tolerance checks. Exception handling differs under `BOOST_NO_EXCEPTIONS` and GPU-support macros. Relative error around zero depends on Boost.Math's `relative_difference` semantics and can magnify small absolute differences.

## Test/build signals
Signals include Boost.Test failures for unexpected non-finite values, gross errors, wrong errno mappings, and unexpected exceptions. Statistics from `test_result` provide min/max/mean/RMS evidence for numerical quality.
