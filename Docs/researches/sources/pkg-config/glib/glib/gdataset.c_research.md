# Research: sources/pkg-config/glib/glib/gdataset.c

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gdataset.c`
- Purpose: implements keyed “datalist” attachment and location-based “dataset” attachment for arbitrary pointers, including destroy notifications.
- Core structures/symbols: `GDataElt` stores `key/data/destroy`; `_GData` is a variable-sized array of elements; `_GDataset` binds a `location` pointer to a datalist. Low pointer bits store flags/lock state via `G_DATALIST_GET_POINTER`, `G_DATALIST_SET_POINTER`, and `DATALIST_LOCK_BIT`.
- Concurrency model: standalone datalists use pointer bit-locking; datasets add a global `g_dataset_global` mutex plus `g_dataset_location_ht` hash and a one-entry cache `g_dataset_cached`.
- Mutation engine: `g_data_set_internal()` handles insert/replace/remove for both datalists and datasets, including special “remove without notify” behavior signaled by non-NULL fake destroy value; destroy callbacks are invoked only after unlinking.
- Public integration role: backs `g_dataset_*` and `g_datalist_*` APIs used by GObject-style metadata attachment and other side-channel storage patterns.
- Dependencies: atomic/pointer bit locks, `GHashTable`, `GQuark`, GLib allocators, and thread/trace infrastructure.
- Risks: pointer tagging assumes alignment and tightly couples storage to atomic pointer semantics; `g_dataset_foreach()` / `g_datalist_foreach()` are documented as not thread-safe; `g_datalist_foreach()` appears to call `func (d->data[i]...)` after locating key at index `j`, which looks fragile and possibly wrong if entries move during callbacks.
- Study notes: this is classic GLib infrastructure code optimized for small metadata tables and low allocation overhead, not for ordered traversal or lock-free reads.
