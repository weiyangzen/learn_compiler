# Research: sources/pkg-config/glib/glib/gnulib/g-gnulib.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gnulib/g-gnulib.h`
- Compatibility shim that adapts imported gnulib sources to GLib conventions.
- Important configuration: private symbol renaming (`asnprintf` -> `_g_gnulib_asnprintf`, etc.), allocator redirection (`malloc/realloc/free` -> `g_malloc/g_realloc/g_free`), and `HAVE_SNPRINTF` normalization based on `HAVE_C99_SNPRINTF`.
- Dependencies include `config.h`, `<stdlib.h>`, and the full `glib/glib.h` umbrella, making gnulib code consume GLib types and allocation semantics.
- Integration role: this header is the boundary layer allowing bundled gnulib printf code to coexist inside GLib without symbol collisions or allocator mismatches.
- Risks: macro replacement is broad and invasive; included order matters. Any gnulib source expecting raw libc allocation semantics instead gets GLib’s fatal-on-OOM behavior.
- Study notes: the missing conventional `#define __G_GNULIB_H__` after the include guard `#ifndef` is notable in the visible snippet; if not present elsewhere, repeated inclusion protection would be broken.
