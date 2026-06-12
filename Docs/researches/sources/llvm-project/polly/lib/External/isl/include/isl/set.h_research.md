# Research: sources/llvm-project/polly/lib/External/isl/include/isl/set.h

## Purpose
`set.h` declares the broad public API for isl sets and basic sets. It covers construction, inspection, constraint manipulation, set algebra, lexicographic optimization, sampling, dimension operations, hulls, fixed values/strides, matrix conversion, point conversion, parsing, and printing.

## Important APIs/Data Structures
The primary opaque types are `isl_basic_set` and `isl_set`, declared via `map_type.h`/`set_type.h`. API groups include dimension and space queries, context access, tuple/dimension names and ids, local-space and div access, constructors (`empty`, `universe`, `nat_universe`, orthant), copy/free, intersection/union/product/subtraction/complement/application, affine preimages, hulls and redundancy/equality detection, parsing/printing/dumping, fixing and bounding dimensions, lexmin/lexmax and min/max multi-affine extraction, parameter extraction/binding, emptiness/subset/equality/disjointness/singleton/box/boundedness queries, dimension insert/move/project/remove/eliminate/split, local div handling, constraints dropping, gist/coalesce, stride/fixed-box queries, basic-set iteration, point iteration/conversion, lifting, lexicographic relation generation, parameter alignment/drop, matrix extraction/construction, coefficient/solution transforms, and dim min/max.

## Control Flow
A typical set workflow constructs or parses a set, annotates dimensions, intersects or subtracts constraints, simplifies it, queries shape or bounds, samples points/basic sets, converts to maps or matrices, and prints results. Most transformations consume the input set and return a new owned set, while query/traversal APIs keep inputs. Traversal callbacks receive owned basic sets or points.

## Dependencies
It includes `id_type.h`, `map_type.h`, `aff_type.h`, `list.h`, `mat.h`, `point.h`, `local_space.h`, `val_type.h`, `stdint.h`, `stride_info.h`, and `fixed_box.h`. It references maps/basic maps, affine/multi-affine objects, matrices, points, local spaces, values, ids, stride info, and fixed boxes.

## Integration Points
`map.h` converts between maps and wrapped sets. `point.h` and polynomial evaluation use sampled/constructed points. `mat.h` supports matrix extraction and construction. `lp.h` optimizes affine objectives over basic sets. Schedule domains are union-set extensions of set concepts.

## Risks
Space compatibility and parameter alignment are major correctness risks. Projection, div removal, and hull operations can lose precision or be expensive. Callback ownership is nontrivial. Counting or point iteration can be infeasible for large or parametric sets. Bounds and fixed-value helpers can return null/unknown values that callers must handle.

## Test/Build Signals
Tests should cover parsing/printing, set algebra, space mismatch failures, dimension transformations, sampling and point conversion, lexicographic extrema, matrix round trips, stride/fixed-box extraction, gist/coalesce, local div removal, and traversal callbacks. Build signals include successful inclusion with `map.h`, `point.h`, and `mat.h`.
