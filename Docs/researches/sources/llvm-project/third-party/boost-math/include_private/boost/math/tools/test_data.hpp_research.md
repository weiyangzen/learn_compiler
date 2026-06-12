# Research: sources/llvm-project/third-party/boost-math/include_private/boost/math/tools/test_data.hpp

## Purpose
This private utility builds deterministic numeric test datasets for Boost.Math tests and emits them as CSV or C++ array code.

## Important APIs/data structures
`parameter_type` describes input generation modes: `random_in_range`, `periodic_in_range`, `power_series`, `single_value`, `plus_minus_value`, and `dummy_param`. `parameter_info<T>` stores mode, numeric bounds, and counts/exponents. Factory helpers create common parameters. `test_data<T>` stores unique rows as `std::set<std::vector<T>>` and provides STL-like iteration, comparison, size, and `insert` overloads for functors taking one to five parameters. Output helpers include `get_user_parameter_info`, `write_csv`, and `write_code`.

## Control flow
Each `insert` overload creates point sets for its parameters, walks their Cartesian product, appends non-dummy inputs to a row, calls the supplied functor, unpacks scalar or tuple-like results into the row, inserts the row, and suppresses `std::domain_error` rows when exceptions are enabled. Point generation uses fixed-seed `mt19937` random distributions, periodic stepping, power-series scaling, or explicit single values, then truncates values to float precision.

## Dependencies
It uses Boost.Math config/assert/tuple/real_cast helpers, Boost.Algorithm trim, Boost.LexicalCast, Boost.TypeTraits, standard or Boost random depending on C++11 random availability, and standard set/vector/iostream.

## Integration points
It pairs with `test.hpp` by generating rows whose trailing fields are expected outputs. `write_code` emits `std::array<std::array<T, N>, M>` fixtures using the `SC_` macro convention used in Boost.Math tests.

## Risks
The Cartesian-product insert overloads can explode in size for multi-argument functions. Values are truncated to float precision intentionally, which is useful for float tests but may surprise high-precision consumers. `std::set` sorting deduplicates rows and changes insertion order. Interactive input paths are unsuitable for automated test generation unless scripted.

## Test/build signals
Useful signals are stable row counts, deterministic generated datasets, successful `write_code` compilation, and absence of assertion failures for invalid ranges, counts, or parameter modes.
