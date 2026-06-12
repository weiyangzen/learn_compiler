# Research: sources/llvm-project/polly/lib/External/isl/include/isl/space_type.h

## Purpose
`space_type.h` forward-declares `isl_space` and defines the dimension-kind enum shared by most isl APIs.

## Important APIs/Data Structures
It declares exported opaque `struct isl_space` and typedefs it to `isl_space`. `enum isl_dim_type` defines `isl_dim_cst`, `isl_dim_param`, `isl_dim_in`, `isl_dim_out`, `isl_dim_set` as an alias for output dimensions, `isl_dim_div`, and `isl_dim_all`.

## Control Flow
There is no runtime control flow. Other APIs use `enum isl_dim_type` values to select parameter, input, output/set, local-div, or all dimensions.

## Dependencies
It includes `isl/ctx.h` for export annotations and C API support.

## Integration Points
This is a foundational type header for `space.h`, `map.h`, `set.h`, `local_space.h`, `point.h`, `multi.h`, schedules, and polynomial APIs.

## Risks
The alias `isl_dim_set = isl_dim_out` can confuse code that switches between set and map spaces. `isl_dim_cst`, `isl_dim_div`, and `isl_dim_all` are not valid for every operation, so callers must follow each API's accepted dimension kinds.

## Test/Build Signals
Compile tests should include this header standalone and use each enum constant in representative API calls. Runtime validation occurs through dimension-query and transformation tests in set/map/space APIs.
