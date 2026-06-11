# Research: sources/pkg-config/glib/glib/gtimezone.h

Source group: `group-007624-8a71378f266b`
Grouped report: `Docs/researches/groups/group-007624-8a71378f266b_research.md`

## `sources/pkg-config/glib/glib/gtimezone.h`
- Public API for immutable, refcounted time zone objects and interval queries.
- Important symbols: opaque `GTimeZone`, enum `GTimeType` (`STANDARD`, `DAYLIGHT`, `UNIVERSAL`), constructors (`g_time_zone_new`, `_utc`, `_local`), ref management, interval find/adjust functions, and read-only accessors (`get_abbreviation`, `get_offset`, `is_dst`).
- Dependencies: `<glib/gtypes.h>` for scalar types and public export macros; include gate prevents direct inclusion outside `<glib.h>`.
- Integration role: defines the user-visible contract for converting between UTC/local timestamps and interval metadata, with interval IDs returned as opaque integers from the lookup functions.
- Risks/study notes: callers must treat interval indices as zone-specific and ephemeral; the API exposes DST disambiguation explicitly via `GTimeType`, which matters around fallback transitions.
