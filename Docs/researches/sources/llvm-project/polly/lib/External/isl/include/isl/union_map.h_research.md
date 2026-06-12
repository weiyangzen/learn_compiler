# Research: sources/llvm-project/polly/lib/External/isl/include/isl/union_map.h

## Purpose

`union_map.h` declares the public C API for `isl_union_map`, the isl object representing a union of maps over possibly different tuple spaces. It exposes construction, lifetime, dimensional queries, set/map conversion, algebraic operations, domain/range transformations, predicates, iteration, parsing, printing, and list helpers used by clients such as Polly schedule/dependence code and binding generators.

## Important APIs and Data Structures

- Opaque types are supplied through `isl_union_map_type.h`; the header primarily uses `isl_union_map`, `isl_union_set`, `isl_map`, `isl_set`, `isl_space`, `isl_val`, and affine wrapper types.
- Constructors and ownership APIs include `isl_union_map_from_basic_map`, `isl_map_to_union_map`, `isl_union_map_from_map`, `isl_union_map_empty_ctx`, `isl_union_map_empty_space`, `isl_union_map_copy`, and `isl_union_map_free`.
- Structural APIs include `isl_union_map_dim`, `isl_union_map_get_dim_id`, `isl_union_map_get_space`, `isl_union_map_domain`, `isl_union_map_range`, domain/range maps, wrapping/unwrapping, curry/uncurry, zip, align, and parameter projection.
- Set-like and relation-like transforms include `union`, `subtract`, `intersect`, `intersect_params`, `product`, domain/range products and factors, gist operations, apply-domain/range, reverse, closure/power, lexicographic relations, hulls, equality detection, coalescing, and div computation.
- Predicates and inspection include emptiness, single-valued/injective/bijective/identity checks, subset/equality/disjoint checks, hashing, `foreach_map`, `every_map`, list extraction, containment, and `isa_map`/`as_map` narrowing.

## Control Flow

This header has no implementations, but its call flow is implied by ownership annotations. Callers typically build a union map from a map/basic map or from input text, refine it with intersections/gists/projections, derive domains or ranges, then iterate individual maps or convert to a singleton map when `isa_map` succeeds. Transforming functions consume `__isl_take` arguments and return new `__isl_give` objects; predicate and iterator functions accept `__isl_keep` handles.

## Dependencies

The header depends on isl type declarations and annotations from `space_type.h`, `aff_type.h`, `map_type.h`, `union_map_type.h`, `printer.h`, and `val_type.h`. It also relies on generated list macros, `isl_ctx`, `isl_bool`, `isl_stat`, `isl_size`, C `FILE`, and the annotation macros used by the interface generator.

## Integration Points

`union_map.h` is a central API boundary for Polly and isl clients that model schedules, dependences, and access relations spanning multiple statement spaces. It integrates with `union_set.h` through domain/range operations, with affine APIs through preimage and pointwise comparison operations, with printers/parsers for textual isl syntax, and with C++/Python binding generation through `__isl_export`, `__isl_constructor`, and `__isl_overload` annotations.

## Risks

Misusing ownership annotations can leak or double-free relation objects. Domain/range product, factor, wrapped-domain, curry, and preimage operations are sensitive to tuple-space compatibility and can fail or produce empty results when spaces are not aligned. Singleton narrowing through `as_map` must only be used after checking `isa_map` or equivalent invariants. APIs returning `isl_bool`/`isl_size` can encode errors, so clients must not treat them as plain nonnegative integers without checking isl conventions.

## Test and Build Signals

Build signals include successful compilation of C clients and generated C++/Python bindings against this declaration surface. Runtime signals include parser/printer round trips for union maps, correct domain/range extraction, closure/power exactness reporting, expected results for set algebra across mixed spaces, iterator callbacks seeing each contained map once, and no ownership warnings or leaks under tests that consume and retain union maps.
