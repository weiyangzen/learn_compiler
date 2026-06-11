# Research: sources/pkg-config/glib/glib/gi18n.h

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/gi18n.h`
Application-oriented gettext macro wrapper. Unlike `gi18n-lib.h`, `_` expands to plain `gettext()` and contextual forms route through GLib helpers with `domain == NULL`, meaning the process default textdomain is used. Integration role is header-only convenience for apps rather than libraries; study note: behavior depends on runtime `bindtextdomain()`/`textdomain()`/`setlocale()` setup and differs intentionally from the library-scoped variant.
