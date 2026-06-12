# Research: sources/llvm-project/polly/lib/External/isl/include/isl/space.h

## Purpose
`space.h` declares the API for `isl_space`, the dimensional schema used by sets, maps, affine expressions, schedules, and polynomials. Spaces track parameters, input/output or set dimensions, tuple ids/names, dimension ids/names, wrapping/product structure, and compatibility.

## Important APIs/Data Structures
The key type is opaque `isl_space` from `space_type.h`. APIs include allocation for unit/map/set/params spaces, copy/free, shape queries, parameter/id/name management, tuple id/name management, dimension id/name management, dimension add/insert/drop/move, joins/products/factors, conversions between set/map/domain/range/params spaces, wrapping/unwrapping, zip/curry/uncurry operations, equality and compatibility checks, dimension counts, flattening, parsing, string conversion, printing, and dumping.

## Control Flow
Callers usually create a space first, attach tuple or dimension metadata, derive set/map/domain/range spaces, align parameters with another space, then pass the space into constructors for sets, maps, affines, schedules, or polynomials. Transformations consume and return spaces.

## Dependencies
It includes `ctx.h`, `space_type.h`, `id_type.h`, and `printer.h`. It depends on `isl_ctx`, `isl_id`, `isl_printer`, and `enum isl_dim_type`.

## Integration Points
Every dimensional isl object exposes or consumes `isl_space`. `local_space.h` extends it with local divs. `map.h`, `set.h`, `polynomial.h`, and `schedule.h` use spaces for construction, alignment, and compatibility checks.

## Risks
Dimension type confusion is common: `isl_dim_set` aliases `isl_dim_out`, while map spaces distinguish input and output. Wrapped/product spaces require shape checks before factoring, currying, or unwrapping. Tuple ids and names affect equality/compatibility in subtle ways. Deprecated helpers should be avoided in new code.

## Test/Build Signals
Tests should cover allocation shapes, id/name attachment, dimension movement, domain/range/set/map conversions, wrapping/product/factor operations, zip/curry/uncurry guards, equality/parameter matching, flattening, and parse/print round trips.
