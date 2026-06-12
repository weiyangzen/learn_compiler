# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/septic_hermite.hpp

## Purpose
Defines public wrappers for seventh-degree Hermite interpolation using values and first three derivative sequences.

## Important APIs/Data Structures
`septic_hermite<RandomAccessContainer>`, `cardinal_septic_hermite<RandomAccessContainer>`, and `cardinal_septic_hermite_aos<RandomAccessContainer>` expose `operator()`, `prime`, `double_prime`, and `domain()` while constructing detail objects with value, first-, second-, and third-derivative data.

## Control Flow
Each wrapper moves its inputs to the corresponding detail class. Evaluation methods delegate directly, so interval selection and polynomial formulas live entirely in `septic_hermite_detail.hpp`.

## Dependencies
Includes `<algorithm>`, `<stdexcept>`, `<memory>`, and `detail/septic_hermite_detail.hpp`. Direct include scan for this 147-line file: `#include <algorithm>`, `#include <stdexcept>`, `#include <memory>`, `#include <boost/math/interpolators/detail/septic_hermite_detail.hpp>`

## Integration Points
Public endpoint for the highest-order Hermite interpolation family in this group, aligned with the cubic and quintic public wrapper conventions.

## Risks
Large derivative data surface increases the chance of container length mismatches or wrong derivative scaling. Public users may expect a third-derivative query because third derivatives are supplied, but the wrapper exposes value through second derivative only.

## Test/Build Signals
Tests should cover all wrapper variants, polynomial reproduction up to degree seven, node derivative matching, and domain boundary exceptions.
