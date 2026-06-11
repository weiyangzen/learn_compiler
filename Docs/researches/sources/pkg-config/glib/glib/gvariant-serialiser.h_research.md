# Research: sources/pkg-config/glib/glib/gvariant-serialiser.h

Source group: `group-007627-16a8863128a2`
Grouped report: `Docs/researches/groups/group-007627-16a8863128a2_research.md`

## `sources/pkg-config/glib/glib/gvariant-serialiser.h`

Purpose: declares the private/public-facing serialiser interface used to manipulate raw serialized `GVariant` container data.

Important symbols/configuration:
- `GVariantSerialised` is the core transport struct: `GVariantTypeInfo *type_info`, `guchar *data`, `gsize size`.
- `GVariantSerialisedFiller` is the callback contract used during size computation and serialization to provide child metadata/content.
- API surface is grouped by role:
  - deserialization helpers: `g_variant_serialised_n_children()`, `g_variant_serialised_get_child()`
  - serialization helpers: `g_variant_serialiser_needed_size()`, `g_variant_serialiser_serialise()`
  - misc/integrity: `g_variant_serialised_is_normal()`, `g_variant_serialised_byteswap()`
  - validators: `g_variant_serialiser_is_string()`, `g_variant_serialiser_is_object_path()`, `g_variant_serialiser_is_signature()`
- `GLIB_AVAILABLE_IN_ALL` marks the declarations for broad GLib symbol availability.

Dependencies:
- Directly depends on `gvarianttypeinfo.h`; callers must already operate in terms of `GVariantTypeInfo`, not just public `GVariantType`.
- Uses GLib scalar types and calling conventions.

Integration role:
- Provides the contract implemented by `gvariant-serialiser.c` and consumed by the rest of GLib’s GVariant internals.
- Encapsulates the “serialized view” abstraction used for recursive container walking and emission.

Risks:
- The interface exposes low-level invariants without encoding them in types; misuse of `type_info`, alignment, or `size` will fail only via assertions or downstream corruption.
- `GVariantSerialisedFiller` is powerful but easy to misuse because it must behave consistently across “query size” and “write bytes” phases.

Study notes:
- Read this header together with the long invariants comment at the top of `gvariant-serialiser.c`; the header alone is intentionally minimal.
- The distinction between public `GVariant` APIs and this lower-level serialized form is central to understanding GLib’s layering.
