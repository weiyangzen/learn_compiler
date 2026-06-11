# Research: sources/pkg-config/glib/glib/gversion.h

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gversion.h`
Purpose: public declarations for runtime version globals and compile-time version checking.

- Important symbols: `glib_*_version` globals, `glib_check_version()`, and macro `GLIB_CHECK_VERSION(major,minor,micro)`.
- Header policy: guarded so only `<glib.h>` or GLib-internal builds may include it directly.
- Dependencies: `<glib/gtypes.h>` for base types/macros, `G_BEGIN_DECLS`/`G_END_DECLS`, and `GLIB_VAR`/`GLIB_AVAILABLE_IN_ALL`.
- Integration role: the split between `GLIB_CHECK_VERSION()` and `glib_check_version()` gives consumers both compile-time feature gating and runtime ABI checking.
- Risks: `GLIB_CHECK_VERSION()` checks header version only, not the linked library; code using it for runtime assumptions would be wrong.
- Study notes: the comment block explicitly contrasts compile-time macro values with runtime-exported globals.
