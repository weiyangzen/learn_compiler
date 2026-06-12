# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/whittaker_shannon_detail.hpp

## Purpose
Implements Whittaker-Shannon sinc interpolation for uniformly sampled band-limited data.

## Important APIs/Data Structures
`whittaker_shannon_detail<RandomAccessContainer>` stores samples, origin, spacing, and inverse spacing. It exposes `operator()(t)`, `prime(t)`, indexed sample access, and size/domain-style helpers used by the wrapper.

## Control Flow
Evaluation normalizes the query to sample coordinates and sums sinc-weighted sample contributions, using exact sample shortcuts when the query lands on an integer grid point. The derivative path sums the derivative of the sinc kernel, with special handling near nodes.

## Dependencies
Uses `<cmath>`, Boost assert helpers, Boost constants, `sin_pi`, and `cos_pi` special functions. Direct include scan for this 129-line file: `#include <cmath>`, `#include <boost/math/tools/assert.hpp>`, `#include <boost/math/constants/constants.hpp>`, `#include <boost/math/special_functions/sin_pi.hpp>`, `#include <boost/math/special_functions/cos_pi.hpp>`

## Integration Points
Backs `whittaker_shannon.hpp` and relies on Boost.Math trigonometric special functions for accurate sinc kernels.

## Risks
Infinite-support sinc interpolation is truncated to available samples, causing edge effects. Node-near derivative formulas need careful cancellation handling, and non-band-limited input can overshoot.

## Test/Build Signals
Tests should check exact sample reproduction, derivative of sampled sine waves, behavior near integer sample coordinates, and finite-domain edge accuracy.
