# Research: sources/pkg-config/glib/glib/glist.h

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/glist.h`
- **Purpose:** Public declaration of the `GList` ABI and list APIs.
- **Important symbols:** `struct _GList { gpointer data; GList *next; GList *prev; }`, function prototypes for allocation, mutation, traversal, sorting, and macros `g_list_previous()` / `g_list_next()`.
- **Dependencies/integration:** Public header guarded to only be included via `<glib.h>` or during GLib compilation. Includes `<glib/gmem.h>` and `<glib/gnode.h>` for types like `gpointer`, `GCompareFunc`, `GDestroyNotify`.
- **Risks:** The struct layout is public ABI, so field ordering and names are effectively frozen. Many functions are annotated `G_GNUC_WARN_UNUSED_RESULT`, signaling that ignoring returned heads is a common bug.
- **Study notes:** Versioned availability markers show API evolution, notably `g_list_copy_deep()` as `GLIB_AVAILABLE_IN_2_34`.
