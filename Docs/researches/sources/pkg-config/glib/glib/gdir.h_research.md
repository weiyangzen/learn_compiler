# Research: sources/pkg-config/glib/glib/gdir.h

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gdir.h`
- Purpose: public API for directory iteration.
- Important symbols/config: declares opaque `GDir`, plus `g_dir_open()`, `g_dir_read_name()`, `g_dir_rewind()`, `g_dir_close()`. On Win32, macros rename the public names to UTF-8 variants for ABI compatibility.
- Dependencies/integration: includes `<glib/gerror.h>` and conditionally `<dirent.h>` on Unix; meant to pair with the implementation in `gdir.c`.
- Risks: returned names are borrowed, not copied; callers must not assume ordering or stable storage.
- Study notes: this is a minimal wrapper API by design, leaving metadata queries to other file APIs.
