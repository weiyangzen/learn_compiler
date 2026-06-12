# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/empirical_cumulative_distribution_function.hpp

## Purpose
This header implements an empirical cumulative distribution function from a sample container. It stores sorted observations and evaluates the fraction of samples less than or equal to a query value.

## Important APIs/Data Structures
The primary type is `empirical_cumulative_distribution_function<RandomAccessContainer>`. It derives `Real` from `RandomAccessContainer::value_type`, stores the moved container in `m_v`, provides `operator()(Real x) const` to evaluate the empirical CDF, and provides `return_data()` to move the stored sample data back out.

## Control Flow
Construction rejects empty input, moves the container into the object, and sorts it unless the caller passes `sorted = true`. Evaluation handles values below the minimum as zero and values at or above the maximum as one. Otherwise it uses `std::upper_bound` and divides the number of elements up to that iterator by the sample size.

For integral sample types, the return type is `double`; for non-integral types, the return type is `Real`, selected with `if constexpr`.

## Dependencies
The header uses standard algorithms, iterators, exceptions, type traits, and utility move support. It includes Boost standalone/config checks and requires C++17 features when not in standalone mode.

## Integration Points
This class is a standalone empirical distribution utility in `boost::math`. It integrates with random-access, sortable containers such as `std::vector<T>` and works best when callers can transfer ownership of the sample data.

## Risks
The class assumes sorted data if `sorted = true`; it does not verify that precondition. `return_data()` leaves the object moved-from, so further evaluation is unsafe by convention. The class requires random-access indexing and exact `value_type` use, so it is not a generic iterator-range ECDF.

## Test/Build Signals
Tests should cover empty input rejection, sorted and unsorted construction, duplicate samples, integer return type, floating return type, boundary queries, and moved-out data. Build signals include C++17 `if constexpr` support.
