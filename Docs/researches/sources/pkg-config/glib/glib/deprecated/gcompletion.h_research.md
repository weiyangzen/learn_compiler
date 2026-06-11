# Research: sources/pkg-config/glib/glib/deprecated/gcompletion.h

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/deprecated/gcompletion.h`
- Purpose: deprecated public declarations for `GCompletion`.
- Important symbols: exposed struct layout of `_GCompletion`; function-pointer types `GCompletionFunc` and `GCompletionStrncmpFunc`; all entry points marked `GLIB_DEPRECATED_IN_2_26`.
- Dependencies: inclusion gate requires `<glib.h>` or `GLIB_COMPILATION`; depends on `glib/glist.h` for `GList`.
- Integration role: ABI/header contract for the implementation in `gcompletion.c`; struct exposure means layout is part of compatibility surface.
- Risks: public struct fields allow external code to couple to internals such as cache/prefix; deprecation means callers should expect minimal maintenance.
- Study notes: `strncmp_func` compares byte prefixes, so UTF-8-safe completion relies on calling `g_completion_complete_utf8()` after ordinary filtering.
