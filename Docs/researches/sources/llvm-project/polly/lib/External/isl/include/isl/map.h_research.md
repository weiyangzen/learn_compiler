# Research: sources/llvm-project/polly/lib/External/isl/include/isl/map.h

## Purpose
`map.h` is the broad public API for isl maps and basic maps. It declares construction, inspection, transformation, set/map relational algebra, lexicographic optimization, wrapping/flattening, dimension manipulation, hulls, sampling, printing, parsing, hashing-adjacent operations, and conversions between maps and sets.

## Important APIs/Data Structures
The central opaque types are `isl_basic_map` and `isl_map`, declared in `map_type.h`. Major API groups include dimension and space queries, tuple/dimension name/id handling, constructors (`empty`, `universe`, `identity`, lexicographic relations), copy/free, set operations (`union`, `intersect`, `subtract`, `complement`), relational composition (`apply_domain`, `apply_range`), products/factors, preimages through multi-affine objects, bounds/fixes, deltas, hulls, dimension projection/removal, ordering/equating constraints, wrapping/unwrapping, domain/range extraction, binding, lexicographic min/max, and string/printer/file parsing.

## Control Flow
Most operations consume input maps and return new maps or related set/basic-map objects. Query operations keep inputs and return `isl_bool`, `isl_size`, names, ids, spaces, or affine divs. Relational workflows commonly start by constructing a map from a space or parsed string, constrain it by intersecting domain/range/params, compose it with other maps, simplify through coalescing/equality detection/hulls, then extract domain/range, deltas, samples, or lexicographic optima.

## Dependencies
The header includes `ctx.h`, `space_type.h`, `vec.h`, `mat.h`, `printer.h`, `local_space.h`, `aff_type.h`, `list.h`, `map_type.h`, `val_type.h`, `stdint.h`, `stride_info.h`, and `fixed_box.h`. It also uses set, id, affine, multi-affine, value, list, and printer types declared through these includes and related type headers.

## Integration Points
`map.h` is a core integration point for the entire isl API. `set.h` reuses map types and conversion functions; `schedule.h` and `schedule_node.h` depend on maps and union maps for schedules and dependence relations; polynomial APIs apply folds through maps; stream/printer APIs parse and print maps; local spaces are derived from basic maps.

## Risks
The API surface is large and strongly space-sensitive. Many transformations require matching parameters, compatible domain/range spaces, or wrapping/product shapes. Ownership annotations must be followed precisely because most transformation calls consume inputs. Lexicographic and hull operations may be expensive, and integer-div removal/projection can alter precision. Exported and non-exported declarations have ABI implications.

## Test/Build Signals
Strong signals include parsing/printing round trips, space mismatch error tests, relational composition tests, domain/range restriction tests, union/intersection/subtraction behavior, dimension movement/projection tests, wrapping/unwrapping tests, lexmin/lexmax verification, and C/C++ compile checks for overload annotations and exported declarations.
