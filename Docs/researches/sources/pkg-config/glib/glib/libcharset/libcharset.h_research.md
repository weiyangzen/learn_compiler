# Research: sources/pkg-config/glib/glib/libcharset/libcharset.h

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/libcharset/libcharset.h`
Purpose: tiny wrapper header around `localcharset.h`, plus relocation-support API declaration.

- Important symbols: includes `localcharset.h`; declares `libcharset_set_relocation_prefix(const char *orig_prefix, const char *curr_prefix)`.
- Dependencies: C/C++ linkage guards only; no GLib-specific types here.
- Integration role: presents the imported GNU libcharset interface boundary; relocation support is declared even though its implementation is not visible in this subset.
- Risks: declared relocation API is only meaningful if `ENABLE_RELOCATABLE` support and implementation exist elsewhere.
- Study notes: this file preserves upstream libcharset naming rather than GLib’s internal `_g_locale_*` naming style.
