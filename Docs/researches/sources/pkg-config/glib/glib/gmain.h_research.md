# Research: sources/pkg-config/glib/glib/gmain.h

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/gmain.h`
- **Purpose:** Public API/ABI definition for GLib main contexts, loops, sources, and built-in source helpers.
- **Important symbols:** Opaque `GMainContext`/`GMainLoop`; partially exposed `struct _GSource`, `GSourceFuncs`, `GSourceCallbackFuncs`; priorities (`G_PRIORITY_HIGH`, `G_PRIORITY_DEFAULT`, `G_PRIORITY_DEFAULT_IDLE`, etc.); lifecycle APIs (`g_source_attach/destroy/ref/unref`), iteration APIs, timeout/idle/child-watch helpers, UNIX-fd helpers, `G_SOURCE_REMOVE`/`G_SOURCE_CONTINUE`.
- **Dependencies/integration:** Includes `gpoll.h`, `gslist.h`, `gthread.h`. Header is installable and part of GLib’s stable public surface.
- **Risks:** `struct _GSource` layout is public, so extensions depend on exact field semantics. Many APIs are only safe when source/context ownership rules are respected.
- **Study notes:** This header is the contract that `gmain.c` implements. Availability markers document API additions such as thread-default contexts, ready times, and UNIX-fd monitoring.
