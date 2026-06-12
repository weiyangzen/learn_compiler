# Research: sources/llvm-project/third-party/boost-math/include/boost/math/concepts/std_real_concept.hpp

## Purpose
Defines `std_real_concept`, an archetype that verifies generic code finds math functions through `std::` using-declarations instead of accidentally relying on global overloads.

## Important APIs/Data Structures
`std_real_concept` stores `std_real_concept_base_type` and provides arithmetic constructors, assignments, operators, and comparisons. Math overloads for this type are placed in namespace `std`, including trig, exp/log, `fmod`, `modf`, `frexp`, `ldexp`, `nextafter`, C++11 inverse hyperbolic functions, `isfinite`, `log2`, and `ilogb`. Boost.Math adds round/trunc wrappers, streams, and tool specializations.

## Control Flow
Operations mostly forward to `std` functions on the stored base value. Stream extraction has platform-specific parsing for some libraries. Boost tool specializations forward precision and limits to the base type.

## Dependencies
Includes Boost policies, special-function forward declarations, standard limits/streams/cmath, Boost round/trunc/modf, precision, and big constant support.

## Integration Points
Used in concept tests to detect incorrect unqualified lookup. Code instantiated with this type should only compile when proper `std` functions are imported into local scope.

## Risks
Adding overloads in namespace `std` is a testing technique and should not be copied into production code. Platform-specific constructors and stream parsing paths can diverge.

## Test/Build Signals
Compile tests should instantiate Boost.Math functions with `std_real_concept`. Failure often signals missing `using std::foo` in generic code. Runtime checks can verify forwarding and stream behavior.
