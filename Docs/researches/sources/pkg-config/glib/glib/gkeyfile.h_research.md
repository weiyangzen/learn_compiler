# Research: sources/pkg-config/glib/glib/gkeyfile.h

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/gkeyfile.h`
- Purpose: Public API declaration for `GKeyFile`.
- Important symbols: `GKeyFileError`, `GKeyFileFlags`, constructors/refcount APIs, load/save APIs, typed getters/setters for strings/locale strings/booleans/integers/int64/uint64/doubles and list variants, comment/group/key removal APIs, plus desktop-entry key macros.
- Dependencies/config: Requires inclusion through `<glib.h>` unless `GLIB_COMPILATION`; uses availability macros (`GLIB_AVAILABLE_IN_ALL`) and `G_GNUC_MALLOC` annotations.
- Integration role: Defines the stable ABI boundary implemented by `gkeyfile.c`; desktop-entry macros let callers avoid hardcoding freedesktop key names.
- Risks: Header exposes legacy `g_key_file_has_key()` semantics where boolean return also signals errors; comments in the implementation call this out. API surface is large, so subtle behavioral differences between raw/value/list/locale functions matter.
- Study notes: Newer desktop-entry constants like `DBusActivatable` and `Actions` are header-level contract even if not specially handled in the visible implementation.
