# Research: sources/pkg-config/glib/glib/gvarianttype.c

Source group: `group-007628-1963bc8672dd`
Grouped report: `Docs/researches/groups/group-007628-1963bc8672dd_research.md`

## `sources/pkg-config/glib/glib/gvarianttype.c`
- Purpose: implementation of the `GVariantType` string/type-system layer: parsing type strings, copying/freeing type descriptors, classifying types, checking subtype relationships, iterating tuple/dict-entry members, and constructing composite types.
- Important symbols: `g_variant_type_string_scan()` is the recursive parser for one complete type string; `g_variant_type_get_string_length()` computes structural extent without requiring NUL termination; `g_variant_type_is_*()` classify definite/basic/container/maybe/array/tuple/dict-entry/variant; `g_variant_type_is_subtype_of()` implements indefinite-supertype matching for `*`, `?`, and `r`; constructors are `g_variant_type_new_array/maybe/tuple/dict_entry`.
- Dependencies and integration role: used by `gvariant.c` for runtime type checking, builder constraints, tuple/array/dict-entry type synthesis, and format-string validation. It includes only light GLib helpers (`gstrfuncs`, `gtestutils`) plus libc `string.h`, reflecting that this layer is mostly string/grammar logic.
- Risks: `g_variant_type_check()` currently returns `TRUE` for all non-NULL inputs because the real validation path is compiled out with `#if 0`; visible callers therefore rely on the caller providing well-formed type strings, and many functions use pointer arithmetic/assertions on that assumption. `g_variant_type_is_subtype_of()` is text-driven and concise, so malformed inputs would be especially dangerous if validation is bypassed.
- Study notes: the type system intentionally supports indefinite types (`*`, `?`, `r`) unavailable as concrete value types but useful for matching. Constructors generally allocate exact serialized type strings rather than richer structs; the “type object” is effectively a validated string slice.
