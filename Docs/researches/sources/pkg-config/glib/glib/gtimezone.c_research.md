# Research: sources/pkg-config/glib/glib/gtimezone.c

Source group: `group-007624-8a71378f266b`
Grouped report: `Docs/researches/groups/group-007624-8a71378f266b_research.md`

## `sources/pkg-config/glib/glib/gtimezone.c`
- Implements `GTimeZone`: construction, refcounting, timezone-data parsing, interval lookup, and accessors for offset/abbreviation/DST state.
- Important symbols/configuration: `struct _GTimeZone` (`name`, `GArray *t_info`, `GArray *transitions`, `ref_count`), parser helpers for RFC3339/POSIX/Windows formats, `zone_info_unix()`, `init_zone_from_iana_info()`, `init_zone_from_rules()`, `g_time_zone_new*()`, `g_time_zone_find_interval()`, `g_time_zone_adjust_time()`, and the global cache guarded by `G_LOCK_DEFINE_STATIC(time_zones)`.
- Dependencies span multiple GLib subsystems: `GArray`, `GHashTable`, `GBytes`, `GMappedFile`, atomics/locks, `GDate`, plus Unix zoneinfo files or Windows registry/`TIME_ZONE_INFORMATION`. Endian conversion helpers rely on `gtypes.h` macros.
- Integration role: this is the core timezone engine behind `GDateTime`-style local/UTC conversion. It normalizes three data sources: constant offsets, POSIX/Windows rule descriptions, and binary IANA TZif files.
- Risks: interval lookup is linear over transitions (`TODO` notes binary search), so large historical zones cost O(n); TZif parsing uses `g_assert()` assumptions on counts and format layout; POSIX parsing only accepts alphabetic zone names and a subset of syntax; cache lifetime/refcount logic is concurrency-sensitive and carefully CAS-based in `g_time_zone_unref()`.
- Study notes: the structure behaves like a threaded interval table, not a rule interpreter at lookup time. `interval 0` is special: for IANA data it falls back to the first non-DST `TransitionInfo`, matching the comment’s interpretation of tzfile semantics.
