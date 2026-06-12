# Research: sources/llvm-project/polly/lib/External/isl/include/isl/union_set.h

## Purpose

`union_set.h` declares the public C API for `isl_union_set`, a union of sets over potentially different spaces. It covers construction, lifetime, parameter and hull operations, set algebra, application of union maps, point iteration, sampling, lexicographic relation construction, parsing, printing, and list helpers.

## Important APIs and Data Structures

- Core construction and lifetime APIs include `isl_union_set_from_basic_set`, `isl_set_to_union_set`, `isl_union_set_from_set`, `isl_union_set_empty_ctx`, `isl_union_set_empty_space`, `isl_union_set_copy`, and `isl_union_set_free`.
- Structural transforms include `universe`, `params`, equality detection, affine/polyhedral/simple hulls, redundancy removal, coalescing, div computation, `lexmin`, `lexmax`, project/drop parameter operations, div removal, and lifting.
- Algebra and application APIs include `add_set`, `union`, `subtract`, `intersect`, `intersect_params`, `product`, `gist`, `gist_params`, and `isl_union_set_apply` with an `isl_union_map`.
- Inspection APIs include `is_params`, emptiness, subset/equality/disjoint/strict-subset checks, hashing, `n_set`, `foreach_set`, `every_set`, list extraction, containment by space, singleton set extraction, `isa_set`/`as_set`, point iteration, sampling, and point-based construction.
- Interop includes lexicographic relation builders returning `isl_union_map`, coefficient/solution conversions, file/string readers, string/printer output, dumping, exported list declarations, and list union.

## Control Flow

The declared APIs support a common sequence of building a union set from one or more sets, simplifying or restricting it, applying a union map to obtain an image, inspecting individual constituent sets or points with callbacks, and serializing results. Functions that transform sets consume their input handles and return new objects, while `foreach_*` and predicate APIs keep the original object and delegate traversal to caller callbacks.

## Dependencies

`union_set.h` includes `isl/point.h` and `isl/union_map.h`, so it depends on point, set, map, space, printer, and union-map declarations transitively. It uses isl ownership annotations, `isl_bool`, `isl_stat`, `isl_size`, list macros, C `FILE`, and C++ linkage guards.

## Integration Points

This API links union maps and point/set abstractions: domains and ranges from `union_map.h` become union sets, and `isl_union_set_apply` feeds a union map back into set transformation. Polly can use it for statement domains and parameter contexts, while generated language bindings depend on the constructor/export/overload annotations to expose idiomatic wrappers.

## Risks

Set-space alignment and parameter alignment are frequent failure points for union operations. Point iteration and sampling may be expensive or undefined for non-finite/empty sets unless callers check return values. `as_set` is only valid for singleton-space union sets. Callback APIs transfer taken objects into callbacks, so callback implementations must respect ownership. Unhandled `isl_bool` error states can be confused with false.

## Test and Build Signals

Build signals include successful inclusion from C and C++ and generated binding compilation. Runtime signals include correct algebra identities, domain application through union maps, parser/printer round trips, callback traversal over each contained set/point, singleton extraction behavior, sample-point behavior for empty and non-empty inputs, and leak-free ownership under sanitizers or isl's test suite.
