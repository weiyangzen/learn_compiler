# Research: sources/llvm-project/polly/lib/External/isl/include/isl/point.h

## Purpose
`point.h` declares the API for `isl_point`, a single coordinate assignment in an isl space. Points are used for sampling sets and evaluating affine or polynomial expressions.

## Important APIs/Data Structures
`isl_point` is declared as a subclass of `isl_basic_set`. APIs include context and space access, zero/void construction, copy/free, coordinate get/set by dimension type and position, conversion to `isl_multi_val`, unsigned coordinate add/subtract helpers, void-point query, printer/string conversion, and dump.

## Control Flow
Typical flow creates or receives a point from a set sample, reads or modifies coordinates, converts it to a value vector or set, and passes it into evaluators such as polynomial evaluation. Transformations consume and return points.

## Dependencies
It includes `stdio.h`, `space_type.h`, and `val_type.h`. It references `isl_space`, `isl_val`, `isl_multi_val`, `isl_printer`, `isl_ctx`, and `enum isl_dim_type`.

## Integration Points
`set.h` converts points to/from basic sets and sets, samples points, and iterates points. `polynomial.h` evaluates qpolynomials and piecewise polynomials at points. Printer APIs provide textual output.

## Risks
Coordinate access must use valid dimension types and positions for the point's space. Void points require special handling because coordinate values may be meaningless. Owned value returns must be freed by callers.

## Test/Build Signals
Tests should cover zero and void points, coordinate get/set, add/subtract helpers, sample-point integration with sets, conversion to multi values, and print/to-string round trips.
