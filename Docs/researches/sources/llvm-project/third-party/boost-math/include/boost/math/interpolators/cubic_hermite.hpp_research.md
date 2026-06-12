# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/cubic_hermite.hpp

## Purpose
Defines public wrappers for cubic Hermite interpolation on irregular, cardinal, and array-of-struct sample layouts.

## Important APIs/Data Structures
`cubic_hermite<RandomAccessContainer>` takes `x`, `y`, and first derivatives; `cardinal_cubic_hermite<RandomAccessContainer>` takes uniform-grid values and derivatives; `cardinal_cubic_hermite_aos<RandomAccessContainer>` reads point objects containing value and derivative components. They expose `operator()`, `prime`, and `domain()`.

## Control Flow
Each wrapper moves data into the corresponding detail class and forwards evaluation calls. Irregular evaluation locates the containing interval by binary search, while cardinal variants compute interval indices from `x0` and `dx`.

## Dependencies
Includes `<memory>` and `detail/cubic_hermite_detail.hpp`. Direct include scan for this 142-line file: `#include <memory>`, `#include <boost/math/interpolators/detail/cubic_hermite_detail.hpp>`

## Integration Points
Serves as the public cubic Hermite include and is also used indirectly by monotone/shape-preserving interpolators such as PCHIP and Makima, which build derivative arrays then reuse the cubic Hermite detail implementation.

## Risks
Input sequences must have consistent lengths and valid derivatives. Cardinal AOS point layout is assumed by convention through `value_type`, so mismatched point shapes fail at compile time or produce wrong component reads.

## Test/Build Signals
Tests should cover irregular and cardinal domains, derivative reproduction at nodes, out-of-domain errors, and AOS data with known value/derivative pairs.
