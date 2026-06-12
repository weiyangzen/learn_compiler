# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/barycentric_rational.hpp

## Purpose
Defines the public scalar Floater-Hormann barycentric rational interpolator wrapper.

## Important APIs/Data Structures
`barycentric_rational<Real>` constructs from x/y iterator ranges and an approximation order, exposes `operator()(Real)`, `prime(Real)`, `eval_with_prime(Real)`, and move-out helpers `return_x()` and `return_y()`.

## Control Flow
The constructor forwards input ranges and the order to `detail::barycentric_rational_imp<Real>` stored in a `std::shared_ptr`. Calls are thin delegations to the implementation object, preserving the implementation's validation and derivative logic.

## Dependencies
Includes `<memory>` and `detail/barycentric_rational_detail.hpp`. Direct include scan for this 100-line file: `#include <memory>`, `#include <boost/math/interpolators/detail/barycentric_rational_detail.hpp>`

## Integration Points
This header is the stable user-facing API while the heavy validation, weight construction, and evaluation logic stays in the detail header. It is included directly by users that need scalar rational interpolation over irregular nodes.

## Risks
Because it delegates through a shared pointer, construction failures and domain behavior come from the detail class. Iterator ranges must remain valid only during construction because values are copied or moved into the implementation.

## Test/Build Signals
Compile with iterator types beyond raw pointers, evaluate interpolation at nodes, compare `eval_with_prime` against separate value/prime calls, and verify move-out helpers leave expected stored vectors available to callers.
