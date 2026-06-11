# Research: sources/pkg-config/glib/glib/gtimer.h

Source group: `group-007624-8a71378f266b`
Grouped report: `Docs/researches/groups/group-007624-8a71378f266b_research.md`

## `sources/pkg-config/glib/glib/gtimer.h`
- Public header for timer/time-value APIs; defines the opaque `GTimer` type and exposes the time utility entry points implemented in `gtimer.c`.
- Important symbols: `GTimer`, `G_USEC_PER_SEC`, `g_timer_new/destroy/start/stop/reset/continue/elapsed`, `g_usleep`, `g_time_val_add`, `g_time_val_from_iso8601`, `g_time_val_to_iso8601`.
- Dependencies: `<glib/gtypes.h>` for `gulong`, `gdouble`, `GTimeVal`, `gboolean`, and direct-include gating via `__GLIB_H_INSIDE__`/`GLIB_COMPILATION`.
- Integration role: ABI boundary for timing services used across GLib consumers; `GLIB_AVAILABLE_IN_ALL` marks API visibility/stability and `G_GNUC_MALLOC` documents ownership on the ISO formatter.
- Risks/study notes: the header still exposes `GTimeVal`-based APIs, so older ABI shapes remain part of the surface; `microseconds` out-param on `g_timer_elapsed()` is intentionally awkward because the implementation computes seconds from a single microsecond counter.
