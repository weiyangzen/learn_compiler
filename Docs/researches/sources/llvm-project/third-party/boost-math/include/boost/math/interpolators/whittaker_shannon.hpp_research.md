# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/whittaker_shannon.hpp

## Purpose
Provides the public wrapper for Whittaker-Shannon sinc interpolation over uniformly spaced samples.

## Important APIs/Data Structures
`whittaker_shannon<RandomAccessContainer>` constructs from samples, origin, and spacing, and exposes `operator()(t)`, `prime(t)`, `operator[](i)`, and `size()`/domain-related forwarding from the detail object.

## Control Flow
The wrapper stores `detail::whittaker_shannon_detail` in a shared pointer and delegates interpolation, derivative, and sample-index access.

## Dependencies
Includes `<memory>` and `detail/whittaker_shannon_detail.hpp`. Direct include scan for this 48-line file: `#include <memory>`, `#include <boost/math/interpolators/detail/whittaker_shannon_detail.hpp>`

## Integration Points
Public endpoint for sinc interpolation clients; the numerical kernel is in the detail header and uses Boost's accurate pi-scaled trigonometric helpers.

## Risks
Users may assume finite support, but evaluation sums across all stored samples. Accuracy depends on sample bandwidth assumptions and edge truncation.

## Test/Build Signals
Tests should verify sample reproduction through both `operator()` and `operator[]`, derivative behavior, and construction with different random-access containers.
