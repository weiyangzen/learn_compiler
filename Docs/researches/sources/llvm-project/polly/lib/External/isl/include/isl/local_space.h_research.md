# Research: sources/llvm-project/polly/lib/External/isl/include/isl/local_space.h

## Purpose
`local_space.h` declares the API for `isl_local_space`, a space enriched with local integer division variables. It is used when affine expressions, basic maps, and basic sets need both the ordinary parameter/domain/range layout and local div definitions.

## Important APIs/Data Structures
The key type is opaque `isl_local_space`. Important operations include construction from `isl_space`, copy/free, context lookup, shape queries (`is_params`, `is_set`, `dim`), tuple/dimension name and id manipulation, `get_space`, `get_div`, and transformations over domain/range, dimensions, params, wrapping, flattening, and intersection. `isl_local_space_lifting` returns an `isl_basic_map` that exposes local divs through a lifting relation.

## Control Flow
The normal usage flow starts from an `isl_space`, converts it to `isl_local_space`, adjusts names/ids/dimensions, and passes it into affine or constraint-building APIs. Transformations consume and return `isl_local_space` values in isl's immutable style. Query calls keep the object and return scalar facts or owned derived objects.

## Dependencies
The header includes `aff_type.h`, `space_type.h`, `printer.h`, and `map_type.h`. It depends on `isl_space`, `isl_aff`, `isl_basic_map`, `isl_id`, `isl_printer`, `isl_ctx`, and `enum isl_dim_type`.

## Integration Points
`local_space` integrates directly with `map.h` and `set.h` through `isl_basic_map_get_local_space` and `isl_basic_set_get_local_space`. It also bridges to affine expression code through `isl_local_space_get_div` and to lifting maps through `isl_local_space_lifting`.

## Risks
Local spaces carry hidden div structure, so dimension operations must preserve or intentionally remove associated local definitions. Domain/range operations only make sense for map-like spaces, while set/params operations need compatible space shapes. Failing to align parameters before intersection can produce errors or unexpected null returns.

## Test/Build Signals
Relevant tests should construct local spaces from set and map spaces, add/drop/insert dimensions, set ids/names, retrieve divs, compare equality, and print/dump results. Build signals include successful compilation wherever affine, set, and map headers include this file together.
