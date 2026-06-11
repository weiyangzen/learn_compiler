# Research: sources/pkg-config/glib/glib/gtypes.h

Source group: `group-007624-8a71378f266b`
Grouped report: `Docs/researches/groups/group-007624-8a71378f266b_research.md`

## `sources/pkg-config/glib/glib/gtypes.h`
- Foundational GLib type/ABI header: scalar typedefs, callback typedefs, endian conversion macros, floating-point bit-layout unions, and `GTimeVal`.
- Important symbols/configuration: `gchar/gint/gboolean/gpointer/...`, callback types like `GCompareFunc`, `GDestroyNotify`, `GHashFunc`, numeric min/max macros, byte-order constants and swap macros, `g_ntohl`/`g_htons`, `GFloatIEEE754`/`GDoubleIEEE754`, `struct _GTimeVal`, and `GLIB_VAR` export rules.
- Dependencies: generated `glibconfig.h` plus `gmacros.h`, `gversionmacros.h`, and `<time.h>`; many later headers in this manifest depend directly on these definitions.
- Integration role: this is the portability layer that fixes GLib’s public binary types and endian behavior across compilers/architectures. The timezone parser uses its BE conversion macros; timer code uses `GTimeVal`; most container APIs use the function-pointer typedefs.
- Risks: many macros depend on compiler intrinsics or inline asm, so portability is macro-configuration-heavy; `gboolean` is an `int`, not C99 `bool`; `GTimeVal` stores `glong` seconds/useconds, which carries 32-bit/Y2038 sensitivity on some ABIs.
- Study notes: the file mixes API surface and low-level ABI mechanics. Understanding it is key for reading the rest of GLib because most “GLib types” are just aliases/macros defined here.
