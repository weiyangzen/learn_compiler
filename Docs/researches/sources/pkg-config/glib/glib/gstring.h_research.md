# Research: sources/pkg-config/glib/glib/gstring.h

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gstring.h`
- Purpose: public `GString` type and API declarations.
- Important symbols/configuration: exposed struct fields `str`, `len`, `allocated_len`; full mutation/formatting API; inline optimization `g_string_append_c_inline()` enabled by `G_CAN_INLINE`; deprecated aliases `g_string_sprintf` and `g_string_sprintfa`.
- Dependencies: `glib/gtypes.h`, `glib/gunicode.h`, `glib/gbytes.h`, `glib/gutils.h`.
- Integration role: ABI-facing mutable string container used broadly in GLib and by downstream consumers.
- Risks: struct fields are public, so callers can violate invariants if they write them directly; inline `g_string_append_c` means ABI-compatible but behaviorally performance-sensitive builds depending on compiler config.
- Study notes: the API distinguishes byte-counted calls (`*_len`) from C-string calls; `g_string_free_to_bytes()` is the zero-copy transfer path for immutable handoff.
