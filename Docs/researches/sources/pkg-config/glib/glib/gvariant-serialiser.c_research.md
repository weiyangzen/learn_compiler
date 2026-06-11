# Research: sources/pkg-config/glib/glib/gvariant-serialiser.c

Source group: `group-007627-16a8863128a2`
Grouped report: `Docs/researches/groups/group-007627-16a8863128a2_research.md`

## `sources/pkg-config/glib/glib/gvariant-serialiser.c`

Purpose: implements low-level `GVariant` container serialization/deserialization helpers over raw bytes, including child counting, child slicing, size calculation, serialization, normal-form checks, byteswapping, and string/object-path/signature validation.

Important symbols/configuration:
- `g_variant_serialised_check()` enforces invariants for `GVariantSerialised`: non-null `type_info`, size consistency for fixed-size types, and alignment constraints for backing memory.
- Container-specific handlers are organized by encoding family:
  - maybe: `gvs_fixed_sized_maybe_*`, `gvs_variable_sized_maybe_*`
  - array: `gvs_fixed_sized_array_*`, `gvs_variable_sized_array_*`
  - tuple/dict-entry: `gvs_tuple_*`
  - variant: `gvs_variant_*`
- Variable-sized containers depend on offset-table helpers: `gvs_read_unaligned_le()`, `gvs_write_unaligned_le()`, `gvs_get_offset_size()`, `gvs_calculate_total_size()`.
- Dispatch macros `DISPATCH_FIXED` and `DISPATCH_CASES` route by `GVariantTypeInfo` kind and element fixed-vs-variable sizing.
- Public serialiser entry points implemented here: `g_variant_serialised_n_children()`, `g_variant_serialised_get_child()`, `g_variant_serialiser_needed_size()`, `g_variant_serialiser_serialise()`, `g_variant_serialised_byteswap()`, `g_variant_serialised_is_normal()`, and validators for string/object path/signature payloads.

Dependencies:
- Depends on private type metadata from `gvarianttypeinfo.h`/`GVariantTypeInfo`, including member layouts (`GVariantMemberInfo`) and type classification.
- Uses GLib byte-order and assertion utilities, UTF-8 validation, ASCII helpers, and type-string scanners.

Integration role:
- This is the binary-layout engine under `GVariant`; higher layers can ask how many children a serialized container has, fetch child slices without full reparse, serialize precomputed children into aligned buffers, or validate canonical form.
- Tuple and dict-entry handling share code because dict entries are structurally tuple-like at the wire level.
- `g_variant_serialised_byteswap()` enables endian conversion recursively using the same child-extraction logic rather than per-type bespoke swap code.

Risks:
- Correctness hinges on exact offset arithmetic and alignment padding rules; variable-sized arrays/tuples are the main complexity hotspot.
- Several recovery behaviors intentionally coerce malformed encodings into empty/zero-like interpretations during child extraction, so callers must distinguish “malformed slice” from “valid empty value” via `data == NULL` and `size`.
- `g_variant_serialiser_is_normal()` treats numeric terminal types as always normal, but booleans/strings/object paths/signatures get stricter checks; normalization bugs would likely show up in padding bytes or offset-array sizing.
- Variant decoding scans backward for the separator NUL and then validates the trailing type string; malformed variant payloads collapse to unit tuple semantics.

Study notes:
- The file’s prologue comments are essential: they describe the binary encoding model more clearly than the code alone.
- For arrays and tuples, study `*_needed_size`, `*_serialise`, and `*_is_normal` together; they encode the same layout rules from three angles.
- Offset sizes are self-referential: the chosen offset width contributes to total size, which then determines whether that width was valid.
