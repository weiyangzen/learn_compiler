# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/vector_barycentric_rational.hpp

## Purpose
Defines the public wrapper for vector-valued barycentric rational interpolation.

## Important APIs/Data Structures
`vector_barycentric_rational<TimeContainer, SpaceContainer>` derives `Real` and `Point`, constructs from time and point containers plus approximation order, and exposes `operator()(t)`, `prime(t)`, and `eval_with_prime(t)`.

## Control Flow
Construction creates `detail::vector_barycentric_rational_imp` in a shared pointer. Runtime calls are thin delegations that return interpolated points or point/value derivative pairs.

## Dependencies
Includes `<memory>` and `detail/vector_barycentric_rational_detail.hpp`. Direct include scan for this 83-line file: `#include <memory>`, `#include <boost/math/interpolators/detail/vector_barycentric_rational_detail.hpp>`

## Integration Points
User-facing include for parametric or vector-space rational interpolation. It separates container ownership and validation into the detail implementation.

## Risks
Point arithmetic requirements and container size rules are not visible in the wrapper. Any change to detail return types directly affects this public API.

## Test/Build Signals
Compile with multiple point container types, evaluate exact nodes, verify derivative paths, and exercise invalid time ordering through the wrapper.
