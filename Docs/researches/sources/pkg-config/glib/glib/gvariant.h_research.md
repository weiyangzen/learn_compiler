# Research: sources/pkg-config/glib/glib/gvariant.h

Source group: `group-007628-1963bc8672dd`
Grouped report: `Docs/researches/groups/group-007628-1963bc8672dd_research.md`

## `sources/pkg-config/glib/glib/gvariant.h`
- Purpose: public ABI header for `GVariant`, exposing the value API, iterator/builder APIs, parser/formatter entry points, and comparison/hash helpers while keeping `GVariant` opaque.
- Important symbols/configuration: `GVariantClass` maps directly to type-string discriminator chars (`'b'`, `'a'`, `'{'`, etc.), which matches `g_variant_classify()` implementation. `GVariantIter` and `GVariantBuilder` are opaque structs with fixed inline storage (`gsize x[16]`), so callers can stack-allocate them without seeing internals. Availability is version-gated with `GLIB_AVAILABLE_IN_*`.
- Dependencies: includes `gvarianttype.h`, `gstring.h`, and `gbytes.h`, showing that public APIs depend on type-descriptor handling, printable strings, and immutable byte buffers.
- Integration role: this is the contract boundary between callers and the implementation in `gvariant.c` plus other unseen files like parsing/core/refcount/serialization support. It also advertises helper APIs not implemented in the visible chunk, such as `g_variant_parse()`, `g_variant_new_parsed()`, and `g_variant_get_data_as_bytes()`.
- Risks and study notes: ABI stability depends on the fixed opaque storage sizes and enum values. Many APIs expose nuanced ownership transfer (`transfer none/full/container`) and varargs behavior; misuse can leak or dangle memory. The header makes clear that `GVariant` is intended as a strongly typed serialized-value ABI, not just a generic boxed object.
