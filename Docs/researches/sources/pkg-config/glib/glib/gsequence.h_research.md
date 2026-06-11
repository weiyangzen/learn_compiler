# Research: sources/pkg-config/glib/glib/gsequence.h

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gsequence.h`
- Purpose: public declaration surface for `GSequence` and iterator APIs.
- Key types: opaque `GSequence`; `GSequenceIter` is typedef’d to `_GSequenceNode`, exposing no fields publicly; `GSequenceIterCompareFunc` compares iterators rather than raw payloads.
- API coverage: lifecycle, traversal, positional iterator retrieval, sorted insertion/search/lookup, range operations, iterator movement/comparison, and value access/update.
- Versioning/ABI notes: symbols are annotated with `GLIB_AVAILABLE_IN_ALL` or `GLIB_AVAILABLE_IN_2_34`/`2.28`, indicating stable exported API/version gating.
- Header discipline: direct inclusion is blocked unless through `<glib.h>` or during GLib compilation.
- Integration role: consumers compile against this header while all tree details remain hidden in `gsequence.c`.
- Study notes: the split between data comparators and iterator comparators is important because Gtk/GLib users sometimes need compare callbacks that inspect sequence context, not only payloads.
