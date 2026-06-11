# Research: sources/pkg-config/glib/glib/gmessages-private.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmessages-private.h`
- Small internal header exposing two non-public logging control functions: `_g_log_set_exit_on_fatal()` and `_g_log_abort()`.
- Dependencies are intentionally narrow: it only includes the public `glib/gmessages.h` API and marks the declarations `G_GNUC_INTERNAL`.
- Integration role: this separates private runtime control hooks from the public logging ABI. Other GLib internals can switch fatal behavior to `_exit(1)` and invoke the common abort path without exporting those details.
- Risks: none visible beyond the obvious process-termination semantics.
- Study notes: this header is a good signal that fatal logging behavior is shared internal infrastructure, not just `gmessages.c` local state.
