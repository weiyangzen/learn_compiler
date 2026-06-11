# Research: sources/pkg-config/glib/glib/gi18n-lib.h

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/gi18n-lib.h`
Library-oriented gettext macro wrapper. It requires `GETTEXT_PACKAGE` to be defined, includes `<libintl.h>`, and maps `_`, `Q_`, `N_`, `C_`, and `NC_` to GLib wrappers using the library’s own domain (`g_dgettext`, `g_dpgettext`). Integration role is compile-time ergonomics for libraries shipping their own translations; risks/study notes: wrong or missing `GETTEXT_PACKAGE` breaks translation domain selection at compile time, and `C_` relies on string-literal concatenation plus `strlen(Context)+1` offset conventions.
