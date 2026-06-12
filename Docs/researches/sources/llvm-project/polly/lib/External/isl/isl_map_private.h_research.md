# Research: sources/llvm-project/polly/lib/External/isl/isl_map_private.h

## Purpose

`isl_map_private.h` defines the internal representation and private API surface for isl maps, sets, basic maps, and basic sets. It is the representation contract used by implementation files that manipulate constraints, local variables, spaces, flags, cached hulls, and ownership directly.

The header intentionally aliases set names to map names for internal reuse, reflecting that `isl_set` is represented as an `isl_map` with a zero-dimensional domain.

## Important APIs and Data Structures

- `struct isl_basic_map` stores reference count, flags, context, `isl_space *dim`, constraint counts, equality and inequality arrays, integer division count and definitions, a sample vector, and allocation blocks.
- `struct isl_map` stores reference count, map flags, two cached simple hulls, context, space, disjunct count, allocated size, and an inline array of `isl_basic_map *` disjuncts.
- Basic-map/basic-set flags track finality, emptiness, implicit-equality and redundancy status, rational/integer semantics, sorting, normalized divs, all-equalities state, and reduced coefficients.
- Map/set flags track disjointness and normalization.
- Allocation and mutation APIs include `isl_basic_map_alloc*`, `isl_map_alloc_space()`, `isl_basic_map_extend*`, `isl_basic_map_alloc_equality()`, `isl_basic_map_alloc_inequality()`, `isl_basic_map_alloc_div()`, drop/free helpers, and add-equality/add-inequality helpers.
- Simplification and canonicalization APIs include `isl_basic_map_simplify()`, `isl_basic_map_finalize()`, `isl_basic_map_gauss()`, div ordering/alignment/sorting, constraint sorting/normalization, duplicate detection, implicit equality detection, and coefficient reduction.
- Projection, gist, disjointness, subset, rationality, preimage, transformation, and conversion helpers expose the internal operations used by map/set implementation files.

## Control Flow

This header does not execute runtime control flow, but it defines how implementation files are expected to move objects through lifecycle stages. A typical basic map is allocated with a space and constraint capacity, filled through add/alloc helpers, simplified or gaussed, and finalized before returning to public APIs. Copy-on-write helpers such as `isl_basic_map_cow()` and `isl_map_cow()` protect shared instances before mutation.

Many operations rely on flag transitions. For example, changing constraints should clear sorted/reduced/no-redundant/no-implicit flags, while finalization sets final flags after redundant div cleanup. Map-level operations manipulate the disjoint and normalized flags when disjuncts are added, removed, or widened.

## Dependencies

The header includes public map/set/list declarations, reordering support, vectors, hashes, block allocation, maybe-aff support, and private or forward-declared structures such as `isl_mat`, `isl_point`, `isl_local_space`, `isl_aff`, and multi-aff types. It depends heavily on isl ownership annotations (`__isl_take`, `__isl_give`, `__isl_keep`) and on the internal convention that sets and maps share layout-compatible structures.

## Integration Points

The file is included by implementation modules such as `isl_map_simplify.c` and `isl_map_subtract.c`, which directly access fields like `n_eq`, `n_ineq`, `eq`, `ineq`, `n_div`, `div`, `p`, and `n`. It also declares private helpers consumed across the isl map subsystem, including subtraction, simplification, gist, disjointness, div alignment, and map/set conversion helpers.

It bridges public API declarations in `<isl/map.h>` and `<isl/set.h>` with internal algorithms that need direct representation access.

## Risks

The internal aliasing between set and map types is powerful but fragile: changing layout assumptions would break many implementation files. Constraint arrays use raw `isl_int **` rows with manually tracked capacities and counts, so mutation routines must maintain row lengths, offsets, sortedness, and flags exactly.

Div definitions can be known, unknown, nested, ordered, aligned, or marked unknown. Many algorithms assume those states are accurate. Cached simple hulls must be invalidated by map mutations, and copy-on-write must be respected to avoid mutating shared objects.

## Test and Build Signals

Build signals include successful compilation of all map/set implementation files against this private API. Test signals include allocation/free under reference sharing, set/map conversions, constraint add/drop operations, div ordering/alignment, simplification/finalization flags, rational versus integer behavior, gist/subtract/disjointness operations, and sanitizer or debug builds catching invalid row access or ownership errors.
