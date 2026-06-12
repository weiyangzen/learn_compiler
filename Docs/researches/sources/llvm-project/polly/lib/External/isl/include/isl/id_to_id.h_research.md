# Research: sources/llvm-project/polly/lib/External/isl/include/isl/id_to_id.h

## Purpose
`id_to_id.h` declares a typed hmap from `isl_id` keys to `isl_id` values. It is a compact template-instantiation header around `isl/hmap.h`.

## Important APIs/Data Structures
The generated opaque map type is `isl_id_to_id`. The header enables string parsing with `ISL_HMAP_HAVE_READ_FROM_STR` and equality with `ISL_HMAP_IS_EQUAL` mapped to `isl_id_to_id_is_equal`. Because the value type is also `isl_id`, `try_get` returns an `isl_maybe_id` from `isl/maybe_id.h`.

## Control Flow
The header defines the hmap template macros for key, value, suffix, and concrete map type, includes `isl/hmap.h`, and then undefines the macros. The resulting API follows the standard hmap lifecycle: allocate, set/drop entries, lookup ids by id key, iterate, compare, parse, print, and free.

## Dependencies
Direct dependencies are `isl/id_type.h` and `isl/maybe_id.h`, plus the included hmap template. The concrete implementation relies on `isl_id` copy/free/hash/equality/print/read support for both keys and values.

## Integration Points
This map is suitable for renaming, substitution, or correspondence tables between isl identifiers. It shares the same key and value type, so it integrates tightly with APIs that already consume or produce `isl_id` and can be used wherever identifier mappings need isl ownership semantics.

## Risks
Because keys and values are both ids, callers must track ownership carefully to avoid confusing the consumed key argument with the consumed value argument in `set`. Equality depends on id equality semantics rather than pointer comparison unless the underlying id operation says otherwise. String parsing can be ambiguous if id textual forms contain syntax that conflicts with the hmap separators, though the actual escaping rules are outside this header.

## Test/Build Signals
Tests should cover setting and replacing id mappings, lookup of missing and present keys, equality for maps with equivalent entries, read/print round trips, traversal callback ownership, and copy-on-write isolation. A link test should confirm the concrete `isl_id_to_id_*` symbols are emitted by the corresponding template instantiation.
