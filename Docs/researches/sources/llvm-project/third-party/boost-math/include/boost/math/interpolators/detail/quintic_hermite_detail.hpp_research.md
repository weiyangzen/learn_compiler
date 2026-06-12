# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/quintic_hermite_detail.hpp

## Purpose
Implements quintic Hermite interpolation with value, first derivative, and second derivative constraints.

## Important APIs/Data Structures
`quintic_hermite_detail<RandomAccessContainer>` handles irregular x-values; `cardinal_quintic_hermite_detail<RandomAccessContainer>` handles uniform grids; `cardinal_quintic_hermite_detail_aos<RandomAccessContainer>` handles point records. APIs include `operator()`, `prime`, `double_prime`, unchecked cardinal helpers, `size`, and `domain`.

## Control Flow
Constructors validate container lengths and data quality. Evaluation selects the local interval by binary search or normalized cardinal index, forms the quintic Hermite polynomial from endpoint values, first derivatives, and second derivatives, and evaluates the requested derivative order.

## Dependencies
Uses `<algorithm>`, `<stdexcept>`, `<sstream>`, `<limits>`, and `<cmath>`. Direct include scan for this 586-line file: `#include <algorithm>`, `#include <stdexcept>`, `#include <sstream>`, `#include <limits>`, `#include <cmath>`

## Integration Points
Backs `quintic_hermite.hpp` and offers the same three layout families as the cubic and septic Hermite detail headers.

## Risks
The polynomial formulas are lengthy and derivative scaling by interval width is easy to get wrong. AOS point component conventions must stay aligned with the public wrapper expectations.

## Test/Build Signals
Tests should reproduce quintic polynomials exactly, verify first and second derivatives at nodes, compare irregular and cardinal behavior, and check domain failures.
