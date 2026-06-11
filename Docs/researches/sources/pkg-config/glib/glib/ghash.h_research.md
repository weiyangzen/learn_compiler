# Research: sources/pkg-config/glib/glib/ghash.h

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghash.h`
Public API header for `GHashTable` and associated callbacks. It exposes opaque `GHashTable`, fixed-layout `GHashTableIter`, lifecycle/mutation/query APIs, iterator APIs, deprecated freeze/thaw no-ops, and built-in hash/equality helpers for strings, integers, doubles, and direct pointers. Dependencies are minimal (`gtypes.h`, `glist.h`); integration role is stable container ABI relied on by both C source and binary consumers. Risks/study notes: `GHashTableIter` layout is intentionally public-but-private for stack allocation, so size/layout is ABI sensitive; docs imply ownership rules and destroy-notifier behavior that callers must respect.
