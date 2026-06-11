# Research: sources/pkg-config/glib/glib/gvarianttypeinfo.h

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gvarianttypeinfo.h`
Purpose: private header declaring the type-info API and the tuple member metadata contract used by `gvarianttypeinfo.c`.

- Important symbols: container discriminator chars `G_VARIANT_TYPE_INFO_CHAR_MAYBE`, `ARRAY`, `TUPLE`, `DICT_ENTRY`, `VARIANT`; opaque `GVariantTypeInfo`; `g_variant_type_info_get_type_char(info)` macro.
- `GVariantMemberInfo` is the key ABI-like layout structure here: `type_info`, `i`, `a`, `b`, `c`, and `ending_type` describe how to locate one tuple/dict-entry member within serialized bytes.
- Ending modes: `G_VARIANT_MEMBER_ENDING_FIXED`, `LAST`, `OFFSET` determine how a caller finds the member’s end once its start is known.
- Dependencies: includes `<glib/gvarianttype.h>` and uses GLib export macros like `GLIB_AVAILABLE_IN_ALL`.
- Integration role: exposes internal helper entry points for type-string lookup, alignment/fixed-size queries, element queries, tuple member inspection, and refcounted acquisition/release.
- Risks: comments describe a nontrivial serialized-layout contract; misuse of `member_info` or failure to respect borrowed-vs-owned semantics can corrupt deserialization logic.
- Study notes: the header documentation is unusually important because it explains the meaning of `i/a/b/c`, which the `.c` file only implements.
