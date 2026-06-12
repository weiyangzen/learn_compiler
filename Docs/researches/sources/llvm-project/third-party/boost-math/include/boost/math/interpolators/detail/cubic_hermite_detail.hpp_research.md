# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/cubic_hermite_detail.hpp

## Purpose
Implements cubic Hermite interpolation for irregular grids, uniform grids, and array-of-struct data layouts.

## Important APIs/Data Structures
`cubic_hermite_detail<RandomAccessContainer>` owns irregular `x_`, `y_`, and `dydx_`; `cardinal_cubic_hermite_detail<RandomAccessContainer>` owns uniform-grid `y_` and `dydx_`; `cardinal_cubic_hermite_detail_aos<RandomAccessContainer>` owns point objects. They expose `operator()`, `prime`, `unchecked_*` helpers for cardinal paths, `size`, and `domain`.

## Control Flow
Constructors validate length consistency, monotone abscissas where applicable, finite values, and positive spacing. Irregular evaluation finds the interval by `upper_bound`; cardinal evaluation computes an interval by `floor((x-x0)/dx)`. Each path evaluates the cubic Hermite basis polynomial or its derivative from local values and slopes.

## Dependencies
Uses `<stdexcept>`, `<algorithm>`, `<cmath>`, `<iostream>`, `<sstream>`, and `<limits>`. Direct include scan for this 439-line file: `#include <stdexcept>`, `#include <algorithm>`, `#include <cmath>`, `#include <iostream>`, `#include <sstream>`, `#include <limits>`

## Integration Points
Backs `cubic_hermite.hpp`, `pchip.hpp`, and `makima.hpp`, making it a shared substrate for direct Hermite and derivative-estimating interpolators.

## Risks
Shared access to members by PCHIP/Makima means layout changes are API-sensitive even inside `detail`. Boundary interval selection and exact right-endpoint queries need careful handling.

## Test/Build Signals
Tests should cover sortedness rejection, exact endpoint values, derivative reproduction, cardinal and irregular agreement on uniform data, and out-of-domain exception messages.
