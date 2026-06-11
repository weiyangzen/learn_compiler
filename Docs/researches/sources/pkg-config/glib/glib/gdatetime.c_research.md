# Research: sources/pkg-config/glib/glib/gdatetime.c

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gdatetime.c`
- Purpose: implements `GDateTime` as an immutable, refcounted Gregorian date/time with microsecond precision, timezone attachment (`GTimeZone *tz` + `interval`), conversion to/from Unix time, arithmetic, ISO week logic, and locale-aware formatting.
- Important symbols/config: internal storage is `days` since `0001-01-01` plus `usec` within day; conversion macros (`UNIX_TO_INSTANT`, `INSTANT_TO_UNIX`, `USEC_PER_*`), leap-year tables, and `HAVE_LANGINFO_TIME`/`HAVE_LANGINFO_OUTDIGIT` gates drive locale formatting behavior.
- Dependencies/integration: heavily depends on `gtimezone` for DST/offset resolution (`g_time_zone_adjust_time`, `g_time_zone_find_interval`, `g_time_zone_get_offset`), GLib allocation/atomics/strings, and locale conversion helpers for `g_date_time_format()`. This is the implementation behind the public API in `gdatetime.h`.
- Risks: `g_date_time_new()` only range-checks `day <= 31` and does not visibly reject invalid month/day combinations like February 31 despite the docs promising `NULL`; `g_date_time_add_full()` ends with `/* XXX validate */`, so post-adjustment bounds validation is incomplete; `g_date_time_to_timeval()` always returns `TRUE` even though its docs discuss range failure on 32-bit `long`; DST-gap normalization intentionally mutates requested wall-clock times.
- Study notes: arithmetic splits into “instant-based” (`g_date_time_add`) versus “calendar-based” (`add_days/months/years`) paths; ISO week/year handling is separate from Gregorian year; formatting is a custom `strftime` subset parser, not a libc passthrough.
