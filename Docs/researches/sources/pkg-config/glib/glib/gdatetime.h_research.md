# Research: sources/pkg-config/glib/glib/gdatetime.h

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gdatetime.h`
- Purpose: public declaration surface for `GDateTime` and `GTimeSpan`.
- Important symbols/config: exposes `G_TIME_SPAN_{DAY,HOUR,MINUTE,SECOND,MILLISECOND}`, typedefs `GTimeSpan` to `gint64`, keeps `GDateTime` opaque, and marks add/transform functions with `G_GNUC_WARN_UNUSED_RESULT`.
- Dependencies/integration: includes `<glib/gtimezone.h>` and is guarded so it may only be included through `<glib.h>` unless building GLib itself.
- Risks: ABI depends on the opaque handle remaining stable while behavior is defined by `gdatetime.c`; callers must respect refcount ownership and immutability.
- Study notes: the header’s API shape makes the distinction between constructors, arithmetic, comparison, getters, timezone conversion, and formatting very explicit.
