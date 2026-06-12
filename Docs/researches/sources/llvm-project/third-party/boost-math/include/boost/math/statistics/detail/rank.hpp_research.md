# Research: sources/llvm-project/third-party/boost-math/include/boost/math/statistics/detail/rank.hpp

## Purpose
This internal header computes zero-based ranks for a range or container, with optional execution-policy support.

## Important APIs/Data Structures
- `detail::rank(first, last)` and `detail::rank(container)` return `std::vector<std::size_t>`.
- Execution-policy overloads are available under `BOOST_MATH_EXEC_COMPATIBLE`.
- `pair_equal` compares only the `.first` value of `(value, original_index)` pairs for duplicate removal.

## Control Flow
The algorithm materializes `(value, original_index)` pairs, sorts them by value then original index, removes duplicate values with `std::unique`, then writes rank positions back into a result vector indexed by original positions. Execution-policy builds use policy-aware `sort` and `unique`; non-execution builds use sequential algorithms.

## Dependencies
It depends on `<cstdint>`, `<vector>`, `<numeric>`, `<utility>`, `<iterator>`, `<algorithm>`, Boost config, and optionally `<execution>`.

## Integration Points
The primary visible consumer in this subset is `chatterjee_correlation.hpp`. It is in `boost::math::statistics::detail`, so it is intended as an implementation helper rather than a stable user API.

## Risks
Duplicate removal shrinks both `rank_vector` and the result vector to the number of unique values, while still assigning by original indices. If duplicates occur at high original indices, this can write past the result vector. The local `std::pair<T, std::size_t> rank;` is default-initialized and then read through `rank.first`, which is problematic for types without meaningful default initialization. Empty input returns an empty result.

## Test/Build Signals
Tests should cover unique values, duplicate values, duplicates with late original indices, empty ranges, custom comparable types, and execution-policy parity. Sanitizer builds are useful because duplicate-heavy inputs can expose out-of-bounds writes.
